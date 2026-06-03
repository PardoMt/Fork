# AUDITORIA.md — Análisis de Arquitectura de Infraestructura CityFix
> Este archivo está preparado para ser creado en el fork una vez las pruebas pasen en verde.  
> Actualmente NO aplica porque ningún repo pasó las pruebas. Se incluye aquí como referencia de lo que debería contener.

---

## 1. Arquitectura de Infraestructura

### Stack tecnológico

| Capa | Tecnología | Versión |
|------|-----------|---------|
| Imagen base | `node:20-alpine` | Alpine 3.x |
| Runtime JS | Node.js | 20.x LTS |
| Gestor de paquetes | npm | bundled |
| Framework de pruebas | Jest | 29.x |
| Base de datos | Supabase (PostgreSQL) | Cloud |
| Orquestación | Docker Compose | v2 |

### Diagrama de arquitectura

```
┌─────────────────────────────────────────┐
│          Docker Compose                 │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │     Contenedor: expo-app          │   │
│  │     (node:20-alpine)             │   │
│  │                                  │   │
│  │  WORKDIR: /app                   │   │
│  │  ├── package.json                │   │
│  │  ├── src/utils/                  │   │
│  │  │   ├── reportEngine.js         │   │
│  │  │   └── reportEngine.test.js    │   │
│  │  └── node_modules/ (volumen)     │   │
│  │                                  │   │
│  │  CMD: npm test → jest            │   │
│  └──────────────────┬───────────────┘   │
│                     │ fetch()           │
│  DNS: 8.8.8.8       │                   │
└─────────────────────┼───────────────────┘
                      │ HTTPS REST API
                      ▼
              ┌───────────────┐
              │   Supabase    │
              │  (PostgreSQL) │
              │  /rest/v1/    │
              │  reports      │
              └───────────────┘
```

## 2. Decisiones de Diseño

### ¿Por qué `node:20-alpine`?
- Imagen minimalista (~180 MB vs ~900 MB de la imagen completa)
- Incluye Node.js 20 LTS con soporte activo
- Alpine Linux reduce la superficie de ataque de seguridad

### ¿Por qué el doble volumen?
```yaml
volumes:
  - .:/app              # Monta el código fuente local
  - /app/node_modules   # Volumen anónimo protege node_modules del contenedor
```
El segundo volumen "fantasma" es un patrón estándar de Docker para evitar que el bind mount del host sobreescriba los `node_modules` instalados dentro del contenedor (que pueden tener binarios específicos de Linux Alpine).

### ¿Por qué DNS `8.8.8.8`?
Muchas redes institucionales (colegios, universidades) bloquean la resolución DNS por defecto. Forzar Google DNS `8.8.8.8` garantiza que el contenedor pueda resolver `*.supabase.co`.

### ¿Por qué pruebas E2E en lugar de unitarias?
Las pruebas validan la integración real entre el motor de reportes y la base de datos en la nube, certificando no solo que el código compile, sino que la infraestructura completa (red + Supabase + credenciales) funciona correctamente.

## 3. Estabilidad de la Arquitectura

✅ Imagen base fija con versión específica (`node:20`)  
✅ `package-lock.json` presente (dependencias reproducibles)  
✅ Aislamiento de dependencias con volumen anónimo  
✅ DNS externos para resiliencia de red  
✅ Timeout configurable en Jest (10000ms)  
✅ Manejo de errores con try/catch en `getReports()`  

⚠️ Credenciales hardcodeadas en el código (riesgo de seguridad)  
⚠️ Sin health check en el contenedor  
⚠️ Sin estrategia de reintentos para fallos de red  

---

*Auditoría realizada por: Auditor QA Externo — CityFix Auditoría Cruzada*
