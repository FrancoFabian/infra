# Nginx Gateway (On-Prem)

This folder contains the reverse proxy config used by `infra/docker-compose.yml`.

## Routing
- `/` -> `frontend:3000` (Next.js app)
- `/api/*` -> `backend:8080` (Spring Boot API)
- `/media/*` -> static files from host bind mount (`/srv/mrw-media` by default)

Rate limiting is enabled for:
- `POST /api/feedback-chat`
- `POST /api/feedback-chat/improve-message`

## Start
```bash
docker compose --env-file infra/env/.env -f infra/docker-compose.yml up --build -d
```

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

## Optional TLS placeholders
- Put cert files under `infra/nginx/certs/`.
- Add `listen 443 ssl;` and certificate directives in `nginx.conf`.
- Then publish `443:443` in compose.
