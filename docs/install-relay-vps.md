# Relay on any VPS (script only)

[`relay/relay-setup.sh`](../relay/relay-setup.sh) configures any Ubuntu or
Debian server as a relay, without Terraform. It is idempotent: run it again
after every change of the tenants list.

## Prerequisites

- Ubuntu 22.04+ or Debian 12+, with systemd and OpenSSH server, and a public
  IPv4.
- Root access with `sudo`, through an SSH **key** (the script disables
  password login for SSH, for every user).
- Ports **22**, **443** and **8123** open in the provider's firewall. The
  script opens them in iptables on the VM itself.
- Nothing else listening on 443 or 8123 (the script stops with
  `port 443 held by ...` otherwise). It disables nginx's default HTTP site:
  nothing listens on port 80.
- The public key of each Home Assistant, shown by the SSH Relay integration
  ([install-integration.md](install-integration.md), step 2).

The script installs what is missing: `nginx`, `libnginx-mod-stream`,
`iptables-persistent`, `jq`.

## 1. Write the tenants list

Start from [`relay/tenants.example.json`](../relay/tenants.example.json):

```json
{
  "tenants": {
    "alice": {
      "domain": "alice.duckdns.org",
      "port": 18123,
      "public_key": "ssh-ed25519 AAAA... ha-ssh-relay-alice"
    }
  }
}
```

Rules: name `[a-z0-9-]{1,24}` (Unix user `relay-<name>`), port an integer in
18000-18999 and unique, domain a lowercase DNS name and unique, public key a
single-line `ssh-ed25519` key. The list must not be empty.

## 2. Preview (optional)

`--render` validates the list and writes the files the script would install
into a directory, without root and without touching the system:

```bash
bash relay-setup.sh --render ./preview tenants.json
ls ./preview   # sshd_global.conf  sshd_match.conf  nginx.conf  authorized_keys/<name>
```

## 3. Apply

```bash
scp relay/relay-setup.sh tenants.json admin@relay.example.com:
ssh admin@relay.example.com sudo env RELAY_ADMIN_USER=admin bash relay-setup.sh tenants.json
```

`RELAY_ADMIN_USER` names your admin account (default `ubuntu`): the script
checks that it keeps its login (step 7). Leave it out if you log in as
`ubuntu`.

In order, the script:

1. installs the missing packages;
2. validates the list, and stops without changing anything if a tenant is
   invalid (`tenant <name>: <reason>`);
3. creates or updates each `relay-<name>` user (group `ha-relay`, shell
   `nologin`, locked password, `authorized_keys` with
   `restrict,port-forwarding,permitlisten="127.0.0.1:<port>"`);
4. writes `/etc/ssh/sshd_config.d/00-ha-relay.conf` (`PasswordAuthentication no`)
   and the `Match` blocks at the end of `/etc/ssh/sshd_config`, between
   `# BEGIN ha-relay` and `# END ha-relay`;
5. writes `/etc/nginx/stream.d/ha-relay.conf` (stream server on 443 and 8123,
   `ssl_preread`, domain → `127.0.0.1:<port>`, unknown names closed, 100 connections per client IP) and
   includes it from `nginx.conf`;
6. accepts 22, 443 and 8123 in iptables and saves the rules;
7. checks `sshd -t`, `nginx -t`, and with `sshd -T` that an admin login
   (checked as user `RELAY_ADMIN_USER`, default `ubuntu`) gets no
   `ForceCommand` and no password login, and
   that each tenant can only listen on its port, then
   reloads sshd (open sessions stay up) and nginx;
8. checks that nginx really listens on 443 and 8123, then removes the
   `ha-relay` users no longer in the list, after cutting their sessions;
9. prints the host key fingerprint:

   ```
   relay-setup: host key fingerprint (pinned by the integration):
   256 SHA256:... root@relay (ED25519)
   ```

Every modified file is backed up next to itself
(`<file>.ha-relay-bak.<YYYYmmddHHMMSS>`); after a successful run, only the 5
most recent of these are kept for each file. Other backups (e.g.
`sshd_config.bak.*` made by hand or by an older script) are never removed.
From the first write until the listeners are checked, any failure (or `^C`, or
a dropped SSH session) restores those backups and the services. User removals
happen only after that point, once the new configuration is loaded, and are
not rolled back.

Exit codes: `0` on success; `1` on an invalid list, a usage error or a failed
step (after rollback); `130` when interrupted.

## 4. Point the domains at the relay

Set each tenant domain's A record to the VPS IP. With the Duck DNS app in Home
Assistant, set its `ipv4` option to the relay IP, or it keeps writing your home
IP back. Then check, in Home Assistant, that the SSH Relay status is
`connected` and that its `host_key_fingerprint` attribute matches the
fingerprint printed by the script.

## Updates and automatic reboot

Ubuntu installs security updates on its own (`unattended-upgrades`) but never
reboots by default, so a new kernel stays inactive. To reboot when an update
requires it:

```bash
sudo bash relay-setup.sh --auto-reboot 04:00 tenants.json
```

The time is the server's (`timedatectl`). This installs `unattended-upgrades`
if missing and writes `/etc/apt/apt.conf.d/52ha-relay-auto-reboot`. Remote
access is down during the reboot, then the tunnels reconnect on their own.
Without the option, the script leaves this setting as it is; delete the file
to go back.

## fail2ban (optional)

The script does not install fail2ban: SSH only accepts keys. To ban scanners
anyway, `sudo apt install fail2ban`, then write
`/etc/fail2ban/jail.d/ha-relay.local`:

```ini
[sshd]
enabled = true
mode = aggressive
banaction = nftables-multiport
maxretry = 5
findtime = 1h
bantime = 1d
# Home IPs of the tenants, and yours: a ban also cuts the tunnel.
ignoreip = 127.0.0.1/8 ::1 203.0.113.10 203.0.113.20
```

Keep `nftables-multiport`: with the iptables actions, running the script again
would save the bans in `/etc/iptables/rules.v4`. Ubuntu 22.04 does not start
the service on install: `sudo systemctl enable --now fail2ban`, then check with
`sudo fail2ban-client status sshd`.

## Change the tenants

Edit `tenants.json`, copy it again and run the script again. Adding a tenant
creates its user; removing one cuts its sessions and deletes its user (with its
home, once the new configuration is in place; not rolled back); a new key
replaces the old one.

## Legacy `ha-tunnel` user

If the server was used with the older single-tenant setup (user `ha-tunnel`
forwarding `0.0.0.0:8123`), the script keeps that user's sshd section as it is
and, while its tunnel holds 8123, only serves 443 and prints:

```
relay-setup: WARNING: 8123 held by ha-tunnel (legacy); run with --remove-legacy to take it over
```

It still exits `0`. See [migration-from-ssh-tunnel.md](migration-from-ssh-tunnel.md)
for the switch with `--remove-legacy`.
