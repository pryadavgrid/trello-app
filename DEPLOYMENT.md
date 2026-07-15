# Deploying to AWS EC2

Deploys the app to a single EC2 instance with Docker. Everything runs on port 80.

```
Browser  ──:80──>  nginx ┬── /            static React build
                         └── /api/  ────>  backend:8000 ────> db:5432
```

Use `docker-compose.prod.yml` on the server. The plain `docker-compose.yml` is for
local development only (Vite dev server + bind-mounted source) and will not work here.

---

## 0. Push your code to GitHub first

The server gets the code by cloning your repo, so anything not pushed does not exist
as far as EC2 is concerned.

```bash
git add -A
git commit -m "Add production Docker setup for EC2"
git push origin main
```

## 1. Launch the EC2 instance

1. EC2 console → **Launch instance**
2. **Name**: `trello-app`
3. **AMI**: Ubuntu Server 24.04 LTS (64-bit x86)
4. **Instance type**: `t3.small`. (`t2.micro` free tier works only if you add swap in
   step 3 — 1 GB RAM is not enough to build the frontend.)
5. **Key pair**: create one, download `trello-key.pem`
6. **Storage**: 16 GB gp3
7. **Network settings** → Edit → add these inbound rules:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | `0.0.0.0/0` |

Port 80 must be open to `0.0.0.0/0` or the site will not load.

8. Launch, then copy the **Public IPv4 address**.

> The public IP changes every time you stop/start the instance. Allocate an **Elastic
> IP** (EC2 → Elastic IPs → Allocate → Associate) if you want it to stay put.

## 2. Connect

```bash
chmod 400 ~/Downloads/trello-key.pem
ssh -i ~/Downloads/trello-key.pem ubuntu@<EC2_PUBLIC_IP>
```

## 3. Install Docker

Run on the server:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
docker compose version
```

**Only if you chose t2.micro/t3.micro (1 GB RAM)** — add swap or the frontend build
gets killed:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 4. Clone the repo

```bash
git clone https://github.com/pryadavgrid/trello-app.git
cd trello-app
```

## 5. Create `.env.prod`

The app will not start without this — `SECRET_KEY` signs the login tokens and
`POSTGRES_PASSWORD` is the database password.

```bash
cp .env.prod.example .env.prod
nano .env.prod
```

Generate the two values:

```bash
openssl rand -hex 32   # paste as SECRET_KEY
openssl rand -hex 24   # paste as POSTGRES_PASSWORD
```

Leave `BACKEND_CORS_ORIGINS` empty. Save with `Ctrl+O`, `Enter`, `Ctrl+X`.

## 6. Start it

```bash
docker compose --env-file .env.prod -f docker-compose.prod.yml up -d --build
```

First build takes a few minutes. Order is handled for you: Postgres becomes healthy →
migrations run → backend starts → nginx starts.

```bash
docker compose --env-file .env.prod -f docker-compose.prod.yml ps
```

Open **`http://<EC2_PUBLIC_IP>/`** in a browser and register a user.

- App: `http://<EC2_PUBLIC_IP>/`
- API docs: `http://<EC2_PUBLIC_IP>/docs`

## 7. Deploying an update

```bash
cd ~/trello-app
git pull
docker compose --env-file .env.prod -f docker-compose.prod.yml up -d --build
```

New migrations apply automatically. The database volume is untouched, so data stays.

---

## Everyday commands

The flags get tedious, so make an alias:

```bash
echo "alias dcp='docker compose --env-file ~/trello-app/.env.prod -f ~/trello-app/docker-compose.prod.yml'" >> ~/.bashrc
source ~/.bashrc
```

```bash
dcp ps                  # status
dcp logs -f backend     # follow backend logs
dcp logs migrate        # why migrations failed
dcp restart backend     # restart one service
dcp down                # stop (data kept)
dcp down -v             # stop and delete the database
dcp exec db psql -U postgres -d trello_api   # db shell
```

The stack restarts by itself after a reboot.

---

## Troubleshooting

**Build killed / "JavaScript heap out of memory"** — out of RAM. Add swap (step 3) or
use a bigger instance.

**Site does not load, but `curl http://localhost/` works on the server** — port 80 is
not open in the security group.

**502 Bad Gateway** — nginx is up, backend is not. `dcp logs backend`, and
`dcp logs migrate`.

**"SECRET_KEY is still the built-in default"** — put a real `openssl rand -hex 32`
value in `.env.prod`.

**"required variable SECRET_KEY is missing a value"** — you left off
`--env-file .env.prod`.

**Port 80 already in use** — `sudo lsof -i :80`, then
`sudo systemctl disable --now nginx`.

---

## Note

Traffic is plain HTTP, so logins are sent in clear text. That is fine for a demo or
portfolio deployment. If this ever gets real users, put a domain in front of it and
add TLS.
