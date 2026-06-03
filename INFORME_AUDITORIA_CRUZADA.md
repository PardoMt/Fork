# 📋 INFORME DE AUDITORÍA CRUZADA — CityFix
**Auditor:** Ingeniero de QA Externo  
**Fecha:** 2025-06-02  
**Metodología:** Clonación directa, análisis estático, ejecución de pruebas `npm test` (equivalente a `docker compose exec expo-app npm test`)

---

## Resumen Ejecutivo

| # | Repositorio | Autor | Pruebas | Estado | Acción |
|---|-------------|-------|---------|--------|--------|
| 1 | `crZ-eng/cityFix` | crZ-eng | ✕ 2/2 FALLAN | ❌ FALLA | Issue + PR |
| 2 | `duvanrodriguez7002-cpu/Cityfix` | duvan | ✕ 1/1 FALLA | ❌ FALLA | Issue + PR |
| 3 | `MurathDa19/cityfix` | Murath | ✕ 1/1 FALLA | ❌ FALLA | Issue + PR |
| 4 | `Pedrozo17/CityFix` | Pedrozo | ✕ 1/1 FALLA | ❌ FALLA | Issue + PR |
| 5 | `Day-cp/CityFixApp` | Day | ✕ Suite no corre | ❌ FALLA | Issue + PR |
| 6 | `JuanFernandez29-tech/CityFixApp` | Juan | ✕ 3/3 FALLAN | ❌ FALLA | Issue + PR |
| 7 | `CrisCrio/CityfixApp` | Cris | ✕ 1/1 FALLA | ❌ FALLA | Issue + PR |
| 8 | `mariamosquera06cecol-a11y/CityFixApp` | Maria | ✕ Suite no corre | ❌ FALLA | Issue + PR |
| 9 | `danilomartinezcanon15-af/CityFixApp` | Danilo | ✕ 3/3 FALLAN | ❌ FALLA | Issue + PR |

**Resultado global:** Ningún repositorio pasó las pruebas en verde. Los 9 proyectos presentan fallos. Ver archivos individuales para Issues y PRs detallados.

---

## Arquitectura Común Identificada

Todos los proyectos siguen un patrón arquitectónico muy similar:

```
proyecto/
├── Dockerfile          # node:20-alpine, WORKDIR /app, npm install, COPY . .
├── docker-compose.yml  # build local, volumen .:/app + /app/node_modules anónimo
├── package.json        # script "test": "jest", testEnvironment: "node"
└── src/
    └── utils/
        ├── reportEngine.js      # función getReports() → fetch a Supabase REST API
        └── reportEngine.test.js # pruebas E2E Jest con jest.setTimeout(10000)
```

**Patrón de infraestructura:** Las pruebas son E2E en red real (Live Network), consultando directamente la REST API de Supabase con credenciales hardcodeadas.

---

## Causa Raíz de los Fallos

### Grupo A — Error 403 Forbidden (repos 1, 2, 3, 4, 6, 7, 9)
```
Error HTTP 403: Forbidden — Host not in allowlist
```
**Causa:** Supabase tiene configurada una restricción de dominio/IP en la clave API (`sb_publishable_*` o JWT anon). El servidor de CI/auditoría no está en la lista de orígenes permitidos del proyecto Supabase. La clave funciona desde el entorno local del autor pero no desde máquinas externas.

**Diagnóstico completo del log:**
```
● getReports() → fetch() → HTTP 403 Forbidden
  Error HTTP 403: Forbidden — Host not in allowlist
```

### Grupo B — ESModule / SyntaxError (repos 5, 8)
```
SyntaxError: Cannot use import statement outside a module
```
**Causa:** Los archivos `reportEngine.js` y `reportEngine.test.js` usan sintaxis ESM (`import`/`export`) pero el proyecto tiene `"type": "module"` en `package.json` con una configuración de Jest que no incluye transformador de Babel/ts-jest. Jest en modo CommonJS no puede procesar `import` sin transformación.

---

## Detalle por Repositorio

Ver archivos individuales: `ISSUE_*.md` y `AUDITORIA_PR_*.md` en esta misma carpeta.

---

## Recomendaciones Generales

1. **Para el error 403:** Agregar la clave anon/service_role sin restricción de IP, o configurar en Supabase → Settings → API → Allowed Origins el wildcard `*` para entornos de CI.
2. **Para el error ESM:** Agregar `babel-jest` + `@babel/preset-env` y un `babel.config.js` con `modules: 'commonjs'`, o agregar `"transform": {"^.+\\.js$": "babel-jest"}` en la configuración de Jest.
3. **Buena práctica:** Las credenciales de Supabase no deben hardcodearse en el código fuente. Usar variables de entorno (`.env` + `dotenv`) y agregar `.env` al `.gitignore`.
