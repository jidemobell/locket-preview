<p align="center">
  <img src="assets/locket-icon.svg" alt="Locket logo" width="96" />
</p>

<h1 align="center">Locket</h1>

<p align="center">
  <em>The case you carry your PocketBase fleet in.</em>
</p>

**Locket** is a self-hosted control plane and fleet dashboard for [PocketBase](https://pocketbase.io). It sits *on top of* running PocketBase instances — it never forks or bundles PocketBase, and it only works where PocketBase is already running.

- **Not a fork.** Locket reads config, checks health and runs your own scripts.
- **Not a clone.** It is a fleet layer — the native `/_/` admin stays the workbench.
- **Independent.** Built by Atensai; not affiliated with or endorsed by PocketBase.

## What it does

- **Fleet overview** — every PocketBase instance on your server, at a glance
- **Health** — live up/down status per instance
- **Ops at a glance** — uptime, disk usage, backups and PocketBase version per instance
- **Status history** — a rolling sparkline of each instance's health
- **Logs** — view `journalctl` logs per instance, with level filter and live follow
- **Actions** — deploy (`git pull` + migrate + restart) and restart in one click
- **Add project** — create a new instance (name, port, domain) from the dashboard
- **Deep-links** — jump straight into each instance's native admin (`/_/`)
- **Access-key auth** — first-run setup, login, hashed keys, update checker

One embedded binary, installed on the server that already runs PocketBase.

## Open source

Locket is **open source under the MIT license** — full source code and releases live at [atensaiadmin/locket](https://github.com/atensaiadmin/locket).

- **Documentation site:** <https://atensaiadmin.github.io/locket/>
- **Releases:** <https://github.com/atensaiadmin/locket/releases>

### Quick start (from the source repo)

```bash
# localhost only (access via SSH tunnel)
bash install.sh

# expose publicly via Caddy (adds auto-HTTPS)
DOMAIN=locket.example.com bash install.sh

# optionally pre-set the access key at install
DOMAIN=locket.example.com TOKEN=mylongsecret bash install.sh
```

**Requirements:** a server running PocketBase with a `projects.conf` (`/opt/pocketbase/projects.conf`) and systemd (any modern Linux).

## About this repository

This repository is a showcase/preview for Locket. The product itself is developed and released at [atensaiadmin/locket](https://github.com/atensaiadmin/locket).

---

© 2026 Olajide Olaniyan (Atensai). Preview documentation and media: all rights reserved. See [LICENSE](LICENSE). Locket source code is MIT licensed.
