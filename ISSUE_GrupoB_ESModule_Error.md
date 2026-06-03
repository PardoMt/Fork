# 🐛 ISSUE — SyntaxError: Cannot use import statement outside a module
### Aplica a: Day-cp/CityFixApp · mariamosquera06cecol-a11y/CityFixApp

---

**Descripción del bug**

Al ejecutar el flujo de auditoría estándar:
```bash
docker compose up -d
docker compose exec expo-app npm test
```

La **suite de pruebas no puede ni siquiera ejecutarse**, con el siguiente error:

```
FAIL src/utils/reportEngine.test.js
  ● Test suite failed to run

    /home/.../src/utils/reportEngine.test.js:1
    import { fetchReports } from './reportEngine';
    ^^^^^^

    SyntaxError: Cannot use import statement outside a module

      at Runtime.createScriptFromCode (jest-runtime/build/index.js:1505:14)

Test Suites: 1 failed, 1 total
Tests:       0 total
```

**Log completo de terminal:**
```
$ docker compose exec expo-app npm test

> node --experimental-vm-modules node_modules/jest/bin/jest.js

 FAIL src/utils/reportEngine.test.js
  ● Test suite failed to run

    Details:

    /app/src/utils/reportEngine.test.js:1
    ({...}){import { fetchReports } from './reportEngine';
                     ^^^^^^

    SyntaxError: Cannot use import statement outside a module

Test Suites: 1 failed, 1 total
Tests:       0 total
Time:        ~0.2s
```

**Causa raíz identificada**

El `package.json` tiene `"type": "module"` (ESM), y los archivos usan sintaxis ESM (`import`/`export`). Sin embargo, Jest necesita uno de los siguientes para procesar ESM:
- El flag `--experimental-vm-modules` en el script de test (presente en Day, ausente en Maria)
- Un transpilador como `babel-jest` con `@babel/preset-env`

En el caso de Day: el script usa `--experimental-vm-modules` pero la versión de Node/Jest del contenedor no lo soporta completamente con la configuración actual (`"transform": {}`).

En el caso de Maria: el script no tiene el flag y además usa `import` directamente desde `@jest/globals`.

**Solución propuesta (en el PR adjunto)**

**Opción A — Añadir Babel para transformar ESM a CJS (más compatible):**

1. Instalar dependencias:
```bash
npm install --save-dev babel-jest @babel/core @babel/preset-env
```

2. Crear `babel.config.js` en la raíz:
```js
module.exports = {
  presets: [
    ['@babel/preset-env', { targets: { node: 'current' } }]
  ]
};
```

3. Actualizar `package.json` → `jest`:
```json
"jest": {
  "testEnvironment": "node",
  "transform": {
    "^.+\\.js$": "babel-jest"
  }
}
```

4. Actualizar `package.json` → `scripts`:
```json
"test": "jest"
```

**Opción B — Convertir archivos a CommonJS (más simple):**

Cambiar `import`/`export` por `require`/`module.exports`:

```js
// reportEngine.js — cambiar:
export async function fetchReports() { ... }
// por:
async function fetchReports() { ... }
module.exports = { fetchReports };

// reportEngine.test.js — cambiar:
import { fetchReports } from './reportEngine';
// por:
const { fetchReports } = require('./reportEngine');
```

Y eliminar `"type": "module"` del `package.json`.

**Severidad:** Crítica — las pruebas no pueden ejecutarse en absoluto  
**Tipo:** Bug de configuración de módulos JavaScript (ESM vs CJS)  
**Labels:** `bug`, `configuration`, `esm`, `jest`

---

*Reportado por: Auditor QA Externo — Auditoría Cruzada CityFix*
