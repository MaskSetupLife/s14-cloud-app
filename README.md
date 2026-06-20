# S14 · Centro de Datos en la Nube

Aplicación web (Node.js + Express) que integra **tres tipos de almacenamiento en la nube**:

| Tipo de dato | Servicio | Qué guarda |
|---|---|---|
| Estructurado | **Supabase** (PostgreSQL) | Tabla `productos` (nombre, precio, stock…) |
| Semiestructurado | **MongoDB Atlas** | Colección `reportes` con documentos JSON de forma libre |
| No estructurado | **Backblaze B2** (bucket privado) | Imágenes, PDFs, logs — accesibles solo vía URLs firmadas y temporales |

```
Navegador ─▶ Express (server.js) ─┬─▶ Supabase (productos)
                                   ├─▶ MongoDB Atlas (reportes)
                                   └─▶ Backblaze B2 (archivos, bucket privado)
```

---

## 1. Requisitos previos

Cuentas gratuitas en:
- https://supabase.com
- https://www.mongodb.com/cloud/atlas
- https://www.backblaze.com/cloud-storage (B2)
- https://render.com (para el despliegue público)
- Node.js 18+ si quieres probarlo en tu PC antes de desplegar.

---

## 2. Configurar Supabase (datos estructurados)

1. Crea un proyecto nuevo en Supabase.
2. Ve a **SQL Editor** → pega y ejecuta el contenido de [`sql/schema.sql`](./sql/schema.sql). Esto crea la tabla `productos` y le agrega 3 filas de ejemplo.
3. Ve a **Project Settings → API** y copia:
   - `Project URL` → será tu `SUPABASE_URL`
   - `service_role` key (no la `anon` key) → será tu `SUPABASE_SERVICE_KEY`

> Se usa la `service_role` key porque el backend es el único que escribe en la tabla; nunca se expone al navegador.

---

## 3. Configurar MongoDB Atlas (datos semiestructurados)

1. Crea un **cluster gratuito (M0)**.
2. En **Database Access**, crea un usuario con contraseña.
3. En **Network Access**, agrega `0.0.0.0/0` (permitir desde cualquier IP) — necesario porque Render usa IPs dinámicas.
4. En **Database → Connect → Drivers**, copia el connection string. Será tu `MONGODB_URI`. Reemplaza `<password>` por la contraseña real.
5. No necesitas crear la colección `reportes` a mano: se crea sola con el primer documento que insertes desde la app.

---

## 4. Configurar Backblaze B2 (datos no estructurados)

1. Crea una cuenta y ve a **Buckets → Create a Bucket**.
   - Nombre: por ejemplo `s14-archivos-privados` (los nombres de bucket son únicos a nivel global, así que agrégale algo propio).
   - Visibilidad: **Private** (el bucket queda privado, tal como pide la actividad).
2. Abre el bucket creado y copia el **Endpoint** (algo como `s3.us-west-004.backblazeb2.com`) y la **Region** (`us-west-004`).
3. Ve a **App Keys → Add a New Application Key**:
   - Restringe la key a tu bucket (`s14-archivos-privados`).
   - Permisos: lectura y escritura.
   - Guarda el `keyID` → `B2_KEY_ID`
   - Guarda el `applicationKey` (solo se muestra una vez) → `B2_APPLICATION_KEY`

La app usa la **API compatible con S3** de Backblaze, así que no descarga ningún SDK propietario: solo el SDK estándar de AWS S3 apuntando al endpoint de Backblaze.

Como el bucket es privado, los archivos **no tienen URL pública fija**. Cada vez que el usuario pulsa "Generar enlace", el backend crea una **URL firmada (presigned URL)** válida por 1 hora (configurable con `B2_URL_EXPIRATION_SECONDS`). Así se cumple el requisito de "compartir URLs públicas" sin dejar el bucket abierto a internet.

---

## 5. Probar en local (opcional pero recomendado)

```bash
cd s14-cloud-app
npm install
cp .env.example .env
# Edita .env y pega tus credenciales reales de Supabase, MongoDB y Backblaze
npm start
```

Abre `http://localhost:3000`. En la pestaña **Resumen** deberías ver las 3 tarjetas en estado **conectado**. Si alguna dice "sin configurar" o "error de conexión", revisa esa variable de entorno.

---

## 6. Desplegar en Render (URL pública)

1. Sube esta carpeta a un repositorio de **GitHub** (público o privado).
2. En [render.com](https://render.com) → **New → Web Service** → conecta tu repositorio.
3. Configuración del servicio:
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: `Free`
4. En la pestaña **Environment**, agrega las mismas variables del `.env` (SUPABASE_URL, SUPABASE_SERVICE_KEY, MONGODB_URI, MONGODB_DB_NAME, B2_KEY_ID, B2_APPLICATION_KEY, B2_ENDPOINT, B2_REGION, B2_BUCKET_NAME, B2_URL_EXPIRATION_SECONDS). **No subas el archivo `.env` al repositorio** (ya está en `.gitignore`).
5. Haz clic en **Create Web Service**. Render instala dependencias y arranca `npm start`.
6. En unos minutos te da una URL pública del tipo:
   `https://s14-cloud-app.onrender.com`

   Esa es la URL pública que debes compartir para la entrega. Verifica `/api/health` para confirmar que los 3 servicios están conectados en producción.

> Nota: en el plan gratuito de Render, el servicio "duerme" tras ~15 min sin tráfico y el primer request tarda unos segundos en despertar — es normal y no afecta la funcionalidad.

---

## 7. Estructura del proyecto

```
s14-cloud-app/
├── server.js                  # Servidor Express
├── package.json
├── .env.example                # Plantilla de variables de entorno
├── sql/schema.sql              # Script para crear la tabla en Supabase
├── src/
│   ├── config/
│   │   ├── supabaseClient.js   # Cliente Supabase
│   │   ├── mongoClient.js      # Cliente MongoDB Atlas
│   │   └── b2Client.js         # Cliente S3-compatible para Backblaze B2
│   └── routes/
│       ├── productos.routes.js # CRUD datos estructurados
│       ├── reportes.routes.js  # CRUD datos semiestructurados (JSON)
│       ├── archivos.routes.js  # Subida / listado / URL firmada / borrado de archivos
│       └── health.routes.js    # Estado de las 3 conexiones
└── public/                     # Frontend (HTML/CSS/JS sin frameworks)
```

## 8. Endpoints de la API

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/health` | Estado de conexión de Supabase, MongoDB y Backblaze |
| GET/POST/DELETE | `/api/productos` | Datos estructurados |
| GET/POST/DELETE | `/api/reportes` | Datos semiestructurados (JSON) |
| GET/POST/DELETE | `/api/archivos` | Datos no estructurados |
| GET | `/api/archivos/url?key=...` | Genera una URL firmada temporal para un archivo del bucket privado |

## 9. Seguridad

- El bucket de Backblaze B2 es **privado**: nunca se exponen credenciales ni URLs permanentes al navegador, solo URLs firmadas con expiración.
- Las credenciales (`SUPABASE_SERVICE_KEY`, `MONGODB_URI`, `B2_APPLICATION_KEY`) viven solo en variables de entorno del servidor, nunca en el frontend ni en el repositorio.
- `RLS` (Row Level Security) está habilitado en la tabla `productos` de Supabase.
# s14-cloud-app
# s14-cloud-app
# s14-cloud-app
