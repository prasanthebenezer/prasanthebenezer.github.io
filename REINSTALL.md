# Rebuilding the VPS from scratch

How to bring back everything that runs on the VPS: the portfolio and contact form, n8n, Ollama with Open WebUI, the file uploader, ClaudeAgent, Notiq, the Kite console and VoiceStudio. The setup lives in GitHub repos; secrets and data live in a backup file made by `vps-backup` (except Kite's and VoiceStudio's: see step 7).

| What | Where it comes from |
|---|---|
| Portfolio, contact form, cert monitor, ops scripts | repo `prasanthebenezer.github.io` (public) |
| Edge proxy (nginx on 80/443 for every site) | `/root/edge-proxy`, restored from the backup file; also repo `edge-proxy` (private) |
| ClaudeAgent, Notiq, Kite console | repos `ClaudeAgent`, `notiq`, `kite-console` |
| Kite console's database and keys | **not in the backup file**: `/var/backups/kite-console/` on the VPS, keys entered again (step 7) |
| VoiceStudio | public repo `debpalash/VoiceStudio` and the compose file in step 7; its data isn't backed up |
| File uploader at `files.`, and its MCP server for AI apps at `files.`/mcp | repo `vps-uploader` (private) |
| Secrets, TLS certs, n8n data, uploaded files, uploader share links, n8n and Ollama compose files, `/root/edge-proxy` | backup file `vps-backup-<date>.tgz` |
| Ollama models, Open WebUI chats, ClamAV signatures, Docker images | not backed up; downloaded again (models: step 7) |
| AI apps connected to the files MCP server | not backed up; connect them again |

---

## Before you need it: make a backup

A backup runs automatically **every day at about 02:30 UTC** (systemd timer `vps-backup.timer`). Each run writes `/root/backups/vps-backup-<date>.tgz` (its size is mostly the files in `/srv/uploads`, including `AI Trash`) and then deletes older ones, so the newest 3 stay on the VPS. If a run fails, an alert goes to the cert monitor's ntfy topic.

To make one right away, for example after an important change, run `vps-backup` on the VPS. It prints the command to download that file.

### Download backups to your PC

**In the browser (easiest):** log in at https://files.prasanthebenezer.com, open the **Backups** folder and click Download on the one you want. That folder is `/root/backups` mounted read-only, so you can't delete or upload there from the page. Avoid making a Share link for a backup: anyone with the link would get every secret on the VPS.

**Over SSH:** run these in PowerShell on your PC. Each saves into the current folder; to save elsewhere, replace the final `.` with a folder such as `D:\Backups\`.

**The newest backup** (usually all you need):

```
scp "root@187.77.170.101:$(ssh root@187.77.170.101 'ls -t /root/backups/vps-backup-*.tgz | head -1')" .
```

**All 3:**

```
scp "root@187.77.170.101:/root/backups/vps-backup-*.tgz" .
```

Keep the quotes, so the `*` is expanded on the VPS rather than by PowerShell.

**A specific day:** list the backups, then copy the one you want:

```
ssh root@187.77.170.101 ls -lh /root/backups
scp root@187.77.170.101:/root/backups/vps-backup-<date>.tgz .
```

To drag and drop instead, connect with WinSCP using the same SSH key and open `/root/backups`.

The newest backup is enough for a rebuild. The older ones are only useful to get something back as it was a few days earlier.

Keep the file somewhere private, such as a password manager attachment or an encrypted drive. It contains the Gmail app password, reCAPTCHA secret, TLS private keys, and n8n credentials. Never commit it or upload it into the `files.` uploader's Uploads folder (that would also put it inside the next backup).

A backup that stays on the VPS is lost along with the VPS, so download the latest one regularly, and always after anything important changes: new n8n workflows, a password change, or uploads you want kept.

---

## Rebuild

Commands run as root on the new VPS unless they say otherwise. Fresh Ubuntu 24.04 or later is assumed.

### 1. DNS (only if the IP address changed)

At the domain registrar, point these A records at the new IP: `@`, `www`, `n8n`, `webui`, `files`, `tts`, `trade`, `agent`, `notiq`. Wait until `dig +short files.prasanthebenezer.com` shows the new IP.

If the IP changed, every `187.77.170.101` in these instructions becomes the new IP.

### 2. Install the tools

```
apt update && apt upgrade -y
curl -fsSL https://get.docker.com | sh
apt install -y git gh certbot ufw
gh auth login && gh auth setup-git   # needed for the private repos
```

### 3. Firewall

```
ufw allow 22/tcp comment 'SSH'
ufw allow 80/tcp comment 'HTTP'
ufw allow 443/tcp comment 'HTTPS'
ufw enable
```

Turn off SSH password logins as before: set `PasswordAuthentication no` in `/etc/ssh/sshd_config.d/` and run `systemctl reload ssh`, after checking that key login works.

### 4. Clone the two repos

They must sit in `/root`, because symlinks and compose files use these paths.

```
cd /root
gh repo clone prasanthebenezer/prasanthebenezer.github.io
gh repo clone prasanthebenezer/vps-uploader
```

### 5. Restore the backup

From your PC, upload it:

```
scp vps-backup-<date>.tgz root@187.77.170.101:/root/
```

On the VPS:

```
mkdir -p /root/restore && cd /root/restore
tar xzf /root/vps-backup-*.tgz
tar xzf host-files.tgz -C /          # /etc secrets and certs, /srv/uploads, /root/n8n, /root/ollama, /root/edge-proxy, ...
```

**No backup?** See [Without a backup](#without-a-backup) at the end, then continue with step 6.

### 6. Install the ops symlinks, timers and cron jobs

```
R=/root/prasanthebenezer.github.io
ln -sf $R/ops/cert-expiry-check.sh /usr/local/bin/cert-expiry-check.sh
ln -sf $R/ops/n8n-upgrade.sh /usr/local/bin/n8n-upgrade
ln -sf $R/ops/vps-backup.sh /usr/local/bin/vps-backup
ln -sf /root/vps-uploader/set-password.sh /usr/local/bin/uploader-set-password
ln -sf $R/ops/systemd/cert-expiry-check.service /etc/systemd/system/
ln -sf $R/ops/systemd/cert-expiry-check.timer /etc/systemd/system/
ln -sf $R/ops/systemd/vps-backup.service /etc/systemd/system/
ln -sf $R/ops/systemd/vps-backup.timer /etc/systemd/system/
mkdir -p /etc/letsencrypt/renewal-hooks/deploy
ln -sf /root/edge-proxy/hooks/reload.sh /etc/letsencrypt/renewal-hooks/deploy/edge-reload.sh
ln -sfn /root/edge-proxy/sites /root/nginx-sites   # old path, still used by kite-console's install steps
cp /root/vps-uploader/rescan.cron /etc/cron.d/vps-uploader-rescan
systemctl daemon-reload
systemctl enable --now cert-expiry-check.timer certbot.timer vps-backup.timer
```

### 7. Start the stacks, in this order

The order matters: every app joins the shared `edge` network, which must exist first, and Ollama joins n8n's network. The edge proxy starts even while apps are missing (it resolves them per request).

```
# 0. Shared network + edge proxy (the only container on ports 80/443)
docker network create edge
cd /root/edge-proxy && docker compose up -d

# 1. Portfolio + contact form
cd /root/prasanthebenezer.github.io && docker compose up -d --build

# 2. n8n, with its data restored into the volume first
cd /root/n8n && docker compose create
docker run --rm -v n8n_n8n-data:/data -v /root/restore/volumes:/b alpine tar xzf /b/n8n_n8n-data.tgz -C /data
docker compose up -d
n8n-upgrade --check

# 3. Ollama + Open WebUI, then download the models again
cd /root/ollama && docker compose up -d
docker exec ollama ollama pull qwen3.5:4b
docker exec ollama ollama pull llama3.2:3b
docker exec ollama ollama pull nomic-embed-text

# 4. File uploader (the ClamAV scanner needs a few minutes to load signatures)
cd /root/vps-uploader && docker compose up -d --build

# 5. MCP server for AI apps (after the uploader: it uses its scanner network and password)
install -d -m 700 -o 10001 /var/lib/vps-uploader-mcp
cd /root/vps-uploader/mcp-server && docker compose up -d --build
```

Open WebUI starts empty. Create its admin account again at https://webui.prasanthebenezer.com.

**ClaudeAgent** (https://agent.prasanthebenezer.com). `.env` comes back from the backup. Set up the Claude Code bridge first (user `claude`, group `claudebridge`, `/opt/claude-bridge`, `/etc/claude-bridge.env` also from the backup): follow "Claude Code mode" in its README, then sign the `claude` user in again (`sudo -iu claude claude`, `/login`). Group ids can change on a new VPS, so update `BRIDGE_GID` in `.env` before starting:

```
cd /root/ClaudeAgent      # exists already, holding .env, so a plain clone would refuse
git init -q -b main && git remote add origin https://github.com/prasanthebenezer/ClaudeAgent.git
git pull origin main && git branch -u origin/main
sed -i "s/^BRIDGE_GID=.*/BRIDGE_GID=$(getent group claudebridge | cut -d: -f3)/" .env
docker compose create
docker run --rm -v claudeagent_agent-data:/data -v /root/restore/volumes:/b alpine tar xzf /b/claudeagent_agent-data.tgz -C /data
sudo ./set-secrets.sh connector-key   # new connector key; the old one is deliberately not in the backup
docker compose up -d --build
```

The restored `.env` already lists `docker-compose.connectors.yml` in `COMPOSE_FILE`, so the app needs `/etc/claudeagent/connector.key` to exist before it starts (the line above creates it; the key is never printed). Connector tokens in the restored database were encrypted with the old key, so open 🔌 Connectors and sign in to each connector again (or paste its token again). Copy `bridge/claude_bridge.py` to `/opt/claude-bridge/` as the README describes, or Claude Code chats run without connectors.

**Notiq** (https://notiq.prasanthebenezer.com). `.env` and the database dump come from the backup. Load the dump into an empty database before the app starts for the first time:

```
cd /root/notiq      # exists already, holding .env, so a plain clone would refuse
git init -q -b main && git remote add origin https://github.com/prasanthebenezer/notiq.git
git pull origin main && git branch -u origin/main
docker compose up -d --wait db
gunzip -c /root/restore/notiq-db.sql.gz | docker compose exec -T db psql -q -v ON_ERROR_STOP=1 -U notiq notiq
docker compose up -d --build
```

**Kite console** (https://trade.prasanthebenezer.com). **Nothing of it is in `vps-backup`.** Before the old VPS goes, copy the newest `/var/backups/kite-console/console-*.db.gz` somewhere safe; without it the order history, audit log and settings are lost. The keys are entered again: have the Kite API key and secret and the Telegram bot token ready.

```
gh repo clone prasanthebenezer/kite-console /root/kite-console && cd /root/kite-console
apt install -y fail2ban
install -d -m 700 -o 10010 -g 10010 /var/lib/kite-console
install -d -m 750 -o 10010 -g adm /var/log/kite-console
install -m 600 .env.example .env
sed -i "s/^SESSION_SECRET=.*/SESSION_SECRET=$(openssl rand -hex 32)/" .env
./scripts/setup-signals-inbox.sh       # first: it sets KITEREAD_GID, which the compose file needs
./scripts/setup-auth.sh                # console password and authenticator code
./scripts/set-kite-keys.sh             # Kite API key and secret
./scripts/set-agents-token.sh          # starts the research container too
./scripts/setup-readonly-token.sh      # then, for the Claude tab (needs Claude Code installed):
./scripts/setup-claude-readonly.sh analyst
./scripts/setup-claude-bridge.sh       # then `claude setup-token` and `./scripts/setup-claude-bridge.sh token`
docker compose up -d --build
./scripts/setup-telegram.sh            # optional
./scripts/restore-db.sh <console-....db.gz>
```

Then install the login ban, log rotation and nightly backup:

```
cp deploy/fail2ban/filter.d/* /etc/fail2ban/filter.d/ && cp deploy/fail2ban/jail.d/* /etc/fail2ban/jail.d/ && systemctl restart fail2ban
install -m 644 deploy/logrotate/kite-console /etc/logrotate.d/
cp deploy/systemd/kite-console-backup.* /etc/systemd/system/ && systemctl daemon-reload && systemctl enable --now kite-console-backup.timer
```

If the IP address changed, change the whitelisted IP on developers.kite.trade as well, or Kite refuses orders.

**VoiceStudio** (https://tts.prasanthebenezer.com). Not backed up, by choice: voices and generated audio are lost, and the models download again (the image alone is about 17 GB). The compose file isn't in its repo, so it is kept here:

```
gh repo clone debpalash/VoiceStudio /root/voicestudio && cd /root/voicestudio
echo docker-compose.yml >> .git/info/exclude
(umask 077; echo "OMNIVOICE_API_KEY=$(openssl rand -hex 32)" > .env)   # a new key: update whatever uses the old one
docker network inspect edge --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'   # use this for FORWARDED_ALLOW_IPS
```

Save this as `/root/voicestudio/docker-compose.yml`, then run `docker compose up -d`:

```yaml
# Local deployment for this VPS (untracked; listed in .git/info/exclude).
# Served at https://tts.prasanthebenezer.com via the edge proxy (/root/edge-proxy)
# (prasanthebenezer.com/tts redirects there). No published host port.
# Update: docker compose pull && docker compose up -d
services:
  voicestudio:
    image: ghcr.io/debpalash/voicestudio:stable
    container_name: voicestudio
    restart: unless-stopped
    env_file: .env            # OMNIVOICE_API_KEY (chmod 600)
    environment:
      - HF_HOME=/app/omnivoice_data/huggingface
      - OMNIVOICE_DATA_DIR=/app/omnivoice_data
      - PYTHONPATH=/app/backend
      - PYTHONUNBUFFERED=1
      - OMNIVOICE_SERVER_MODE=1
      - OMNIVOICE_ANALYTICS_DISABLED=1
      - OMNIVOICE_ALLOWED_HOSTS=tts.prasanthebenezer.com
      - OMNIVOICE_ALLOWED_ORIGINS=https://tts.prasanthebenezer.com
      - FORWARDED_ALLOW_IPS=172.27.0.0/16   # trust X-Forwarded-* from the edge proxy: the "edge" network's subnet
    volumes:
      - voicestudio-data:/app/omnivoice_data
    mem_limit: 8g             # keep headroom for n8n / Open WebUI / Ollama
    cpus: 3
    healthcheck:
      test: ["CMD", "curl", "-sf", "http://localhost:3900/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 120s
    networks:
      portfolio:
        aliases: [tts]

volumes:
  voicestudio-data:

networks:
  portfolio:
    name: edge
    external: true
```

### 8. Check everything

| Check | Expected |
|---|---|
| `docker ps` | all containers `Up`; none restarting |
| https://prasanthebenezer.com | site loads; send yourself a test message through the contact form |
| https://n8n.prasanthebenezer.com | your workflows are there |
| https://webui.prasanthebenezer.com | answers a prompt |
| https://agent.prasanthebenezer.com | log in; old chats are there; Claude Code mode shows "Connected" |
| https://notiq.prasanthebenezer.com | same sign-in as before; your notes are there |
| https://trade.prasanthebenezer.com | sign in with the new password and code, then **Log in to Kite** |
| https://tts.prasanthebenezer.com | page loads |
| https://files.prasanthebenezer.com | same password as before; files and share links are there |
| `curl -s -o /dev/null -w '%{http_code}' https://files.prasanthebenezer.com/mcp` | `401` (it asks for a sign-in); then connect Claude and other AI apps again |
| `systemctl start cert-expiry-check.service && journalctl -u cert-expiry-check -n 20` | every host in its `HOSTS` list OK |
| `certbot renew --dry-run` | all renewals succeed |

Then clean up: `rm -rf /root/restore /root/vps-backup-*.tgz`, and run `vps-backup` once on the new VPS.

---

## Without a backup

Everything can be rebuilt, but secrets have to be entered again and data is lost: n8n workflows and credentials, uploader share links and uploaded files, Notiq's database and ClaudeAgent's chats.

**Edge proxy.** Clone it instead of restoring it: `gh repo clone prasanthebenezer/edge-proxy /root/edge-proxy`.

**TLS certificates.** nginx won't start without them, so issue them before step 7 while port 80 is free, then switch renewals to the webroot method that the edge proxy serves:

```
certbot certonly --standalone --cert-name prasanthebenezer.com-0001 -d prasanthebenezer.com -d www.prasanthebenezer.com
for d in n8n webui files tts trade agent notiq; do certbot certonly --standalone -d $d.prasanthebenezer.com; done
```

After step 7's edge proxy is up, run this for each certificate (`prasanthebenezer.com-0001`, then each `<sub>.prasanthebenezer.com`):

```
certbot reconfigure --cert-name <name> --webroot -w /root/edge-proxy/webroot
```

**Contact-form secrets** (`/etc/contact-form.env`, chmod 600). Needs a Gmail app password and the reCAPTCHA v2 secret:

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=<gmail address>
SMTP_PASS=<gmail app password>
MAIL_TO=<where messages go>
RECAPTCHA_SECRET=<recaptcha secret key>
```

**Cert monitor** (`/etc/cert-monitor.env`, chmod 600): `NTFY_TOPIC=<your ntfy topic>`. Use the same topic so the ntfy app keeps receiving alerts.

**Uploader secrets.** Run these, then set the password:

```
install -d -m 700 -o 10001 /etc/vps-uploader
openssl rand -hex 32 > /etc/vps-uploader/secret_key
chown 10001 /etc/vps-uploader/secret_key && chmod 400 /etc/vps-uploader/secret_key
install -d -m 2775 -o 10001 /srv/uploads
install -d -m 700 -o 10001 /var/lib/vps-uploader
uploader-set-password            # after step 7 has built the uploader image
```

**n8n and Ollama.** `/root/n8n` and `/root/ollama` aren't in git. Reinstall n8n with the installer from https://get.n8n.io into `/root/n8n`. Then add the localhost-only port, `N8N_HOST`/`WEBHOOK_URL` and the `edge` network (key `portfolio`) to its `compose.yml`, as `ops/n8n-upgrade.sh --check` expects. Recreate `/root/ollama/docker-compose.yml` from the description in `CLAUDE.md`.
