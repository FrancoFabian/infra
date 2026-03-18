# Nginx Gateway (On-Prem)

This folder contains the reverse proxy config used by `infra/docker-compose.yml`.

## Routing
- `/` -> `frontend:3000` (Next.js app)
- `/api/*` -> `backend:8080` (Spring Boot API)
- `/media/*` -> static files from host bind mount (`/srv/mrw-media` by default)

Integrated services in the same compose stack:
- `postgres:5432` for `ms-chatai`

Rate limiting is enabled for:
- `POST /api/feedback-chat`
- `POST /api/feedback-chat/improve-message`

## Start
```bash
docker compose --env-file infra/env/.env -f infra/docker-compose.yml up --build -d
```

By default the gateway binds only to `127.0.0.1:${GATEWAY_HTTP_PORT:-8088}` on the server host.
That keeps the service private and is intended to be consumed through an SSH tunnel.

## Host folder permissions (required)
Create the media folder on host and allow container user write access for backend:
```bash
sudo mkdir -p /srv/mrw-media
sudo chown -R 10001:10001 /srv/mrw-media
sudo chmod -R 775 /srv/mrw-media
```

## Rotate OpenAI API key (no rebuild)
1. Edit `infra/env/.env` and update `OPENAI_API_KEY`.
2. Restart only backend:
```bash
docker compose --env-file infra/env/.env -f infra/docker-compose.yml up -d --no-deps --force-recreate backend
```

## Shared service token
- Backend validates `AUTH_SERVICE_TOKEN`.
- Next.js server routes and `isp-admin` desktop proxy send `FEEDBACK_CHAT_BACKEND_TOKEN`.
- Use the same random value in both variables.

## Database defaults
- `POSTGRES_DB=ms_chatai`
- `POSTGRES_USER=chatai`
- `POSTGRES_PASSWORD=chatai_dev_password`
- `JDBC_URL=jdbc:postgresql://postgres:5432/ms_chatai`

## Access from Windows without exposing the server
Create a local SSH tunnel from Windows to the server:
```powershell
ssh -N -L 8088:127.0.0.1:8088 YOUR_USER@YOUR_SERVER
```

Then open:
- `http://127.0.0.1:8088/` for the Next.js frontend
- `http://127.0.0.1:8088/media/...` for uploaded media

## Optional TLS placeholders
- Put cert files under `infra/nginx/certs/`.
- Add `listen 443 ssl;` and certificate directives in `nginx.conf`.
- Then publish `443:443` in compose.
