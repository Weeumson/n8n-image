# Weeumson house n8n

Canonical clone: **https://github.com/Weeumson/n8n-house.git**

This is the house n8n image and Compose stack for **https://n8n.weeumson.com** on guest **n8n-02** (`debian@192.168.40.20`). Live path on the guest: `/home/debian/n8n-stack/`.

Weeumson staff should clone this repository. The personal mirror [Bwilliamson55/n8n-custom-images](https://github.com/Bwilliamson55/n8n-custom-images) is leftover and is not required.

```bash
git clone https://github.com/Weeumson/n8n-house.git
cd n8n-house
```

## Deploy on n8n-02

```bash
cd /home/debian/n8n-stack
# keep the guest .env (never copy a public .env.example over live secrets)
docker compose build n8n && docker compose up -d
```

That rebuilds `local/n8n-custom:2.46.6` and recreates containers that use the image. Do not run `docker compose down -v` on this guest: it would drop Postgres and n8n volumes.

## Local clone

```bash
cp .env.example .env
# replace dummy values in .env (never commit .env)
docker compose build n8n && docker compose up -d
```

Compose interpolates `${}` from `.env`. Public defaults bind to `127.0.0.1`. On n8n-02, set `BIND_HOST=192.168.40.20` and keep the live encryption key.

## Image

`Dockerfile` starts from `n8nio/n8n:2.46.6` and bakes community nodes into `/opt/n8n-custom-nodes` with `N8N_CUSTOM_EXTENSIONS`. Gather is pinned from npm as `@weeumson/n8n-nodes-gather@0.1.0`. See `CUSTOM-NODES.md`.

## Secrets

Never commit `.env`, webhook signing secrets, SMTP passwords, or `N8N_ENCRYPTION_KEY`. Those stay on the guest (`/home/debian/n8n-stack/.env` and `secrets/`).
