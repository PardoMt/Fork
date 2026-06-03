# 🔧 PULL REQUEST — Fix: Compatibilidad ESM/CJS para que Jest ejecute las pruebas
### Destino: Day-cp/CityFixApp · mariamosquera06cecol-a11y/CityFixApp
### Rama sugerida: `fix/esm-jest-compatibility`

---

## Descripción del cambio

Este PR resuelve el error `SyntaxError: Cannot use import statement outside a module` que impide que Jest ejecute la suite de pruebas. La solución convierte los archivos a CommonJS para máxima compatibilidad con la configuración base de Jest.

## Archivos modificados

### 1. `src/utils/reportEngine.js`

**Antes:**
```js
export async function fetchReports() {
    const URL = 'https://...supabase.co/rest/v1/reports?select=*';
    const API_KEY = 'sb_publishable_...';
    // ...
}
```

**Después:**
```js
const SUPABASE_URL = 'https://...supabase.co';
const API_KEY = 'sb_publishable_...';

async function fetchReports() {
    // mismo cuerpo sin cambios
}

module.exports = { fetchReports };
```

### 2. `src/utils/reportEngine.test.js`

**Antes:**
```js
import { fetchReports } from './reportEngine';
// ...
```

**Después:**
```js
const { fetchReports } = require('./reportEngine');
// resto sin cambios
```

### 3. `package.json` — eliminar `"type": "module"` y simplificar script de test

**Antes:**
```json
{
  "type": "module",
  "scripts": {
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js"
  },
  "jest": {
    "testEnvironment": "node",
    "transform": {}
  }
}
```

**Después:**
```json
{
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "testEnvironment": "node"
  }
}
```

## ¿Por qué este enfoque?

- **Sin dependencias adicionales**: No requiere instalar Babel ni ningún transpilador.
- **Compatibilidad total**: CommonJS es el formato por defecto de Jest y Node.js LTS.
- **Dockerfile sin cambios**: El Dockerfile sigue siendo válido tal cual.
- **Mínimo cambio superficial**: La lógica de `fetchReports()` no se toca, solo la forma de importar/exportar.

## Pruebas realizadas

Después del fix, al ejecutar `npm test` el resultado esperado es:

```
PASS src/utils/reportEngine.test.js
  CityFix API Tests
    ✓ Debe traer datos reales de Supabase y validar estructura (XXXms)

Tests: 1 passed, 1 total
```

⚠️ **Nota:** Si adicionalmente persiste un error 403, aplicar también la solución del Issue `ISSUE_GrupoA_Error403.md` para la restricción de IP en Supabase.

---

*PR generado por: Auditor QA Externo — Auditoría Cruzada CityFix*
