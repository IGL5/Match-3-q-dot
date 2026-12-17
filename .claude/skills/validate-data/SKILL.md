---
name: validate-data
description: Valida data/elements.mock.json y data/levels.mock.json contra los esquemas Zod y comprueba que cada nivel sea resolvible y coherente con specs/03-data-contract.md.
---

# Validate Data

Usa este procedimiento cada vez que se editen archivos en `data/` o `src/schemas/`, o al sustituir los mocks por los datos reales del profesor:

1. **Ejecutar el validador CLI:**

   ```bash
   npm run validate:data
   ```

     
   (Si aún no existe `scripts/validate-data.ts`, avisa de que debe completarse primero la Tarea T1.)
2. **Verificar las 7 reglas de** `specs/03-data-contract.md` **§4:**
   - Esquemas Zod válidos en `elements.mock.json` y `levels.mock.json`.
   - Sin `id` duplicados en `elements`, `levels` ni `boardPalette`.
   - Todas las referencias de `boardPalette`, `referenceSolutionIds` y `guidedSlotIds` existen en `elements`.
   - `coreBase` y `target` dentro de `emissionBounds`.
   - `referenceSolutionIds.length <= coreSlots`, todos presentes en `boardPalette`, sin duplicados si `allowDuplicateEquipped === false`.
   - Si `src/domain/emission/` ya está implementado (T2+): `referenceSolutionIds` alcanza `matched === true`.
   - Si `src/domain/emission/` ya está implementado (T2+): `coreBase` por sí solo da `matched === false`.
3. **Regla de modificación:** Si un nivel o elemento falla, **no** cambies el esquema Zod ni la lógica de `src/domain/` para enmascararlo. Reporta qué regla falló, qué campo concreto corregir en `data/*.json` y qué valor propuesto cumple el contrato.
4. **Recordatorio demo:** Si `isMockData` cambia a `false` (cuando entren los datos reales del profesor), indícalo explícitamente para revisar con el usuario la retirada del aviso `MODO DEMO — Datos químicos ficticios`.