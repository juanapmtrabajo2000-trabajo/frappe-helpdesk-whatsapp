# Frappe Helpdesk + WhatsApp

Imagen Docker propia con **solo apps oficiales de Frappe**:

| App | Versión | De dónde sale |
|---|---|---|
| Frappe Framework | rama `version-16` (estable) | github.com/frappe/frappe |
| Helpdesk | `v16.4.0` | github.com/frappe/helpdesk |
| WhatsApp | `v1.9.0` | github.com/frappe/whatsapp |
| Telephony | `develop` (la exige Helpdesk) | github.com/frappe/telephony |

La imagen la construye **GitHub en sus servidores** (no ocupa disco en el PC) y se guarda en
`ghcr.io/juanapmtrabajo2000-trabajo/frappe-helpdesk-whatsapp`.

## Construir la imagen

1. Pestaña **Actions** → **Construir imagen** → **Run workflow**.
2. Tarda unos 20–40 minutos. Al acabar, el resumen muestra la etiqueta fija, por ejemplo `20261230-1`.

También se construye sola cuando se cambia `apps.json`.

## Probar en el PC (Docker Desktop)

```powershell
mkdir C:\frappe-helpdesk
notepad C:\frappe-helpdesk\docker-compose.yml   # pegar el docker-compose.yml de este repositorio
cd C:\frappe-helpdesk
docker compose up -d
docker compose logs -f create-site
```

Abrir http://localhost:8010/helpdesk — usuario `Administrator`, contraseña `admin` (solo pruebas).

Esto instala **solo Helpdesk** (paso 1). WhatsApp ya está dentro de la imagen pero no hace nada
hasta que se instala.

## Paso 2: activar WhatsApp (cuando Helpdesk ya funcione)

No hace falta descargar nada nuevo:

```powershell
cd C:\frappe-helpdesk
docker compose exec backend bench --site frontend install-app whatsapp
docker compose restart backend queue-long queue-short scheduler websocket frontend
```

Helpdesk detecta WhatsApp solo y lo añade como origen de los tickets.

## Actualizar (sin prisas y probando antes)

1. Cambiar la versión en `apps.json` (por ejemplo Helpdesk `v16.5.0`) y guardar → GitHub construye.
2. Probar la etiqueta nueva en el PC.
3. Si va bien, en el VPS poner esa etiqueta en `image:` y:
   ```bash
   docker compose pull
   docker compose up -d
   docker compose exec backend bench --site frontend migrate
   ```
4. Si algo falla, volver a poner la etiqueta anterior en `image:` y `docker compose up -d`.

**En producción usar siempre una etiqueta fija** (`20261230-1`), nunca `latest`.

## Seguridad

Aquí solo hay código público y configuración. **Nunca** subir a este repositorio contraseñas,
tokens de WhatsApp/Meta ni datos de clientes: eso va en el servidor (`.env` y base de datos).
Para producción, cambiar las contraseñas `admin` del `docker-compose.yml`.
