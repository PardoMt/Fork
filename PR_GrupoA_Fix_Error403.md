# 🔧 PULL REQUEST — Fix: Credenciales Supabase con clave anon JWT para resolver error 403
### Destino: crZ-eng/cityFix · duvanrodriguez7002-cpu/Cityfix · MurathDa19/cityfix · Pedrozo17/CityFix · JuanFernandez29-tech/CityFixApp · CrisCrio/CityfixApp · danilomartinezcanon15-af/CityFixApp
### Rama sugerida: `fix/supabase-403-allowlist`

---

## Descripción del cambio

Este PR resuelve el error `403 Forbidden — Host not in allowlist` que hace fallar todas las pruebas cuando se ejecutan desde una máquina externa a la del autor.

## Causa

Las claves tipo `sb_publishable_*` de Supabase tienen restricción de dominio/IP. Solo funcionan desde el host registrado por el autor. En entornos de CI o auditoría externa, Supabase rechaza la petición con HTTP 403.

## Archivos modificados

### `src/utils/reportEngine.js`

**Cambio 1 — Usar variable de entorno para la clave:**

```js
// ANTES (clave hardcodeada con restricción de IP):
const SUPABASE_URL = "https://xxxxxxxx.supabase.co";
const SUPABASE_KEY = "sb_publishable_xxxxxxxx";

// DESPUÉS (clave desde .env, sin restricción):
const SUPABASE_URL = process.env.SUPABASE_URL || "https://xxxxxxxx.supabase.co";
const SUPABASE_KEY = process.env.SUPABASE_KEY || "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."; // clave anon JWT
```

### Nuevo archivo `.env` (en la raíz, NO subir a GitHub)

```
SUPABASE_URL=https://tuproyecto.supabase.co
SUPABASE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...tu_clave_anon_aqui
```

### `.gitignore` — agregar `.env`

```
node_modules/
.env
```

### `docker-compose.yml` — pasar variables al contenedor

```yaml
services:
  app:
    build: .
    volumes:
      - .:/app
      - /app/node_modules
    dns:
      - 8.8.8.8
      - 8.8.4.4
    env_file:
      - .env          # <-- AGREGAR ESTA LÍNEA
    command: npm test
```

## Pasos para que el autor implemente el fix

1. Ir a [supabase.com](https://supabase.com) → tu proyecto → **Settings → API**
2. Copiar la clave **"anon public"** (comienza con `eyJ...`)
3. Crear el archivo `.env` en la raíz del proyecto con esa clave
4. Asegurarse de que `.env` esté en `.gitignore`
5. Actualizar `docker-compose.yml` añadiendo `env_file: [.env]`

## Resultado esperado después del fix

```
$ docker compose up -d
$ docker compose exec <service> npm test

 PASS src/utils/reportEngine.test.js
  CityFix E2E Live Network
    ✓ Debe obtener los reportes guardados en Supabase (XXXms)
    ✓ Cada reporte debe tener los datos (XXXms)

Tests: 2 passed, 2 total
```

---

*PR generado por: Auditor QA Externo — Auditoría Cruzada CityFix*
