# 🐛 ISSUE — Error 403 Forbidden al ejecutar `npm test`
### Aplica a: crZ-eng/cityFix · duvanrodriguez7002-cpu/Cityfix · MurathDa19/cityfix · Pedrozo17/CityFix · JuanFernandez29-tech/CityFixApp · CrisCrio/CityfixApp · danilomartinezcanon15-af/CityFixApp

---

**Descripción del bug**

Al ejecutar el flujo de auditoría estándar:
```bash
docker compose up -d
docker compose exec expo-app npm test
```

Todas las pruebas fallan con el siguiente error:

```
FAIL src/utils/reportEngine.test.js

  ● CityFix E2E Live Network › Debe obtener los reportes guardados en Supabase

    Error HTTP 403

      at getReports (src/utils/reportEngine.js:18:13)
      at Object.<anonymous> (src/utils/reportEngine.test.js:7:25)

  ● Fallo al obtener reportes: Error HTTP 403: Forbidden — Host not in allowlist

Tests:  X failed, X total
```

**Log completo de terminal:**
```
$ docker compose exec expo-app npm test

> jest

 FAIL src/utils/reportEngine.js
  console.error
    Error: Error HTTP 403
        at getReports (.../reportEngine.js:18:13)

  ● Debe obtener los reportes guardados en Supabase

    Error HTTP 403

      16 |     if (!response.ok) {
    > 17 |       throw new Error(`Error HTTP ${response.status}`);
         |             ^
      18 |     }

Test Suites: 1 failed, 1 total
Tests:       X failed, X total
Time:        ~0.8s
```

**Causa raíz identificada**

La clave API de Supabase (`sb_publishable_*`) tiene habilitada la restricción **"Host Allowlist"** en el dashboard de Supabase. Esto hace que la clave solo funcione desde las IPs/dominios que el autor registró (probablemente `localhost`). Cualquier máquina externa (CI, auditor, compañero de clase) recibe un `403 Forbidden`.

**Pasos para reproducir**
1. Clonar el repositorio en cualquier máquina distinta a la del autor
2. Ejecutar `docker compose up -d`
3. Ejecutar `docker compose exec <service_name> npm test`
4. Observar `Error HTTP 403`

**Solución propuesta (en el PR adjunto)**

Opción A — Deshabilitar la restricción de IP en Supabase:
1. Ir a tu proyecto en [supabase.com](https://supabase.com)
2. Settings → API → "API Settings"
3. Buscar la clave `sb_publishable_*` y eliminar la restricción de Allowed Origins / Host allowlist
4. Guardar cambios

Opción B — Usar la clave `anon` estándar (JWT) en lugar de `sb_publishable_`:
```js
// Cambiar esto:
const SUPABASE_KEY = "sb_publishable_...";

// Por la clave anon de tu proyecto (Settings → API → anon public):
const SUPABASE_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...";
```

Opción C — Variables de entorno (recomendado para producción):
```bash
# .env
SUPABASE_URL=https://tuproyecto.supabase.co
SUPABASE_KEY=eyJ...
```
```js
// reportEngine.js
const SUPABASE_URL = process.env.SUPABASE_URL;
const SUPABASE_KEY = process.env.SUPABASE_KEY;
```

**Severidad:** Alta — bloquea la certificación de QA completa  
**Tipo:** Bug de configuración de credenciales / restricción de red  
**Labels:** `bug`, `configuration`, `network`, `supabase`

---

*Reportado por: Auditor QA Externo — Auditoría Cruzada CityFix*
