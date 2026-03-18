# Despliegue On-Prem Seguro

Este flujo asume:
- servidor Linux accesible por SSH
- Docker y Docker Compose ya instalados
- `isp-dashboard` y `ms-chatai` corriendo en contenedores
- `isp-admin` distribuido como ejecutable Tauri

## 1. Generar el token compartido de servicio

En el servidor:

```bash
openssl rand -hex 32
```

Copia el valor generado. Vas a usar el mismo secreto en dos variables:
- backend: `AUTH_SERVICE_TOKEN`
- frontends server-side/desktop: `FEEDBACK_CHAT_BACKEND_TOKEN`

## 2. Preparar variables del stack

En el servidor:

```bash
cd /ruta/al/repositorio/isp
nano infra/env/.env
```

Ajusta como minimo estos valores:

```env
PUBLIC_BASE_URL=http://127.0.0.1:8088
GATEWAY_BIND_IP=127.0.0.1
GATEWAY_HTTP_PORT=8088

AUTH_TOKEN_REQUIRED=true
AUTH_SERVICE_TOKEN=PEGA_AQUI_EL_TOKEN_GENERADO
AUTH_SERVICE_SUBJECT=isp-edge-clients

FEEDBACK_CHAT_BACKEND_URL=http://backend:8080/api/feedback-chat
FEEDBACK_CHAT_BACKEND_TOKEN=PEGA_AQUI_EL_MISMO_TOKEN_GENERADO

POSTGRES_DB=ms_chatai
POSTGRES_USER=chatai
POSTGRES_PASSWORD=chatai_dev_password
JDBC_URL=jdbc:postgresql://postgres:5432/ms_chatai
JDBC_USER=chatai
JDBC_PASSWORD=chatai_dev_password
```

Si tambien quieres dejar listo el modo JWT para despues:

```env
AUTH_PUBLIC_KEY_PEM=
```

## 3. Crear carpeta de media persistente

En el servidor:

```bash
sudo mkdir -p /srv/mrw-media
sudo chown -R 10001:10001 /srv/mrw-media
sudo chmod -R 775 /srv/mrw-media
```

## 4. Levantar el stack sin exponerlo a internet

En el servidor:

```bash
cd /ruta/al/repositorio/isp
docker compose --env-file infra/env/.env -f infra/docker-compose.yml up --build -d
docker compose --env-file infra/env/.env -f infra/docker-compose.yml ps
curl http://127.0.0.1:8088/healthz
curl http://127.0.0.1:8088/actuator/health
```

Con la configuracion actual:
- Nginx publica solo en `127.0.0.1:8088`
- no hay puerto publico escuchando en la interfaz externa
- accedes desde tu PC por SSH tunnel
- Postgres vive dentro del mismo stack como servicio `postgres`

## 5. Crear el tunnel SSH desde Windows

En PowerShell de Windows:

```powershell
ssh -N -L 8088:127.0.0.1:8088 TU_USUARIO@TU_SERVIDOR
```

Mientras esa sesion siga abierta:
- `http://127.0.0.1:8088/` abre `isp-dashboard`
- `http://127.0.0.1:8088/media/...` sirve adjuntos

Si quieres dejarlo en segundo plano con una ventana dedicada, crea un `.cmd` con:

```bat
@echo off
ssh -N -L 8088:127.0.0.1:8088 TU_USUARIO@TU_SERVIDOR
```

## 6. Configurar isp-dashboard (Next.js en contenedor)

No necesitas exponer secretos al navegador.

El contenedor Next usa:
- `FEEDBACK_CHAT_BACKEND_TOKEN` solo del lado servidor
- `NEXT_PUBLIC_MEDIA_BASE_URL` para construir URLs publicas de media

Con el `.env` anterior ya queda cubierto:

```env
FEEDBACK_CHAT_BACKEND_TOKEN=PEGA_AQUI_EL_MISMO_TOKEN_GENERADO
PUBLIC_BASE_URL=http://127.0.0.1:8088
```

Si cambias el `.env`, recrea frontend y gateway:

```bash
cd /ruta/al/repositorio/isp
docker compose --env-file infra/env/.env -f infra/docker-compose.yml up -d --build frontend gateway
```

## 7. Configurar isp-admin ejecutable

`isp-admin` usa dos mecanismos:
- llamadas API server-side por Tauri usando variables runtime
- URLs de media construidas en build con `VITE_MEDIA_BASE_URL`

### 7.1 Build del ejecutable

Antes de compilar `isp-admin`, en tu maquina de build:

```powershell
cd C:\ruta\al\repo\isp\isp-admin
$env:VITE_MEDIA_BASE_URL="http://127.0.0.1:8088"
npm run build
npm run build:desktop
```

Eso deja el ejecutable apuntando a la URL del tunnel local para adjuntos.

### 7.2 Lanzar el ejecutable con variables runtime

En la PC Windows del operador, crea `start-isp-admin.cmd` junto al `.exe`:

```bat
@echo off
set FEEDBACK_CHAT_BACKEND_URL=http://127.0.0.1:8088/api/feedback-chat
set FEEDBACK_CHAT_BACKEND_TOKEN=PEGA_AQUI_EL_MISMO_TOKEN_GENERADO
set FEEDBACK_CHAT_BACKEND_TIMEOUT_MS=15000
start "" "C:\ruta\isp-admin.exe"
```

Orden correcto:
1. abrir el tunnel SSH
2. ejecutar `start-isp-admin.cmd`

## 8. Validar auth y media

Desde Windows con el tunnel abierto:

```powershell
curl http://127.0.0.1:8088/api/chat/media/capabilities -H "Authorization: Bearer PEGA_AQUI_EL_MISMO_TOKEN_GENERADO"
```

Desde el servidor:

```bash
curl http://127.0.0.1:8088/api/chat/media/capabilities -H "Authorization: Bearer PEGA_AQUI_EL_MISMO_TOKEN_GENERADO"
```

## 9. Rotar el token sin rebuild del backend

En el servidor:

```bash
openssl rand -hex 32
nano infra/env/.env
docker compose --env-file infra/env/.env -f infra/docker-compose.yml up -d --no-deps --force-recreate backend frontend
```

En cada cliente Windows:
- actualiza `FEEDBACK_CHAT_BACKEND_TOKEN` en `start-isp-admin.cmd`

## 10. Opcion avanzada: JWT Ed25519

Si despues quieres migrar a JWT:

En el servidor o en una maquina segura:

```bash
openssl genpkey -algorithm ed25519 -out ed25519-private.pem
openssl pkey -in ed25519-private.pem -pubout -out ed25519-public.pem
cat ed25519-public.pem
```

Usa:
- backend: `AUTH_PUBLIC_KEY_PEM=<contenido del public key>`
- emisor confiable: firma JWT con `ed25519-private.pem`

No pongas la llave privada dentro del navegador.

## 11. Recomendacion de red

Para tu caso, no necesitas VPN para la primera etapa.

La ruta recomendada es:
1. servidor escuchando solo en `127.0.0.1`
2. acceso remoto solo por SSH
3. tunnel `ssh -L`

Solo considera VPN tipo Tailscale si:
- varios usuarios remotos necesitan acceso simultaneo
- quieres evitar abrir y mantener tunnels manuales
- necesitas llegar tambien a otros servicios internos del borde
