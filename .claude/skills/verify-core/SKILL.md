---
name: verify-core
description: Ejecuta la verificación técnica completa del proyecto (typecheck, tests de invariantes, validación de datos y build) y reporta cualquier violación de arquitectura.
---

# Verify Core

Ejecuta y reporta el estado real de cada comprobación (nunca asumas que pasa sin correr el comando):

1. **Comandos obligatorios:**

   ```bash
   npm run typecheck
   npm test
   npm run validate:data
   npm run build
   ```
2. **Auditoría rápida de guardarraíles en** `src/`**:**
   - Comprueba que `src/domain/` no importa `react`, `react-dom`, APIs del DOM (`window`, `document`), `setTimeout`, `requestAnimationFrame` ni `Math.random`.
   - Comprueba que no se introdujeron `any`, `@ts-ignore`, `dangerouslySetInnerHTML`, `catch {}` vacíos ni bucles `while (true)`.
   - Comprueba que `src/` no contiene nombres químicos reales ni efectos numéricos hardcodeados fuera de `data/`.
   - Si falta `data/elements.mock.json` o `data/levels.mock.json` por estar en una etapa previa a T1, indícalo explícitamente.
3. **Salida:** Presenta una lista corta con el resultado `PASS` / `FAIL` de cada comando y chequeo de guardarraíles. Si algún punto falla, muestra el archivo y línea exacta del error y propón el cambio mínimo para arreglarlo **sin** aplicar cambios amplios si no se te ha pedido.