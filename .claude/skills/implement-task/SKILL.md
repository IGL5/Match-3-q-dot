---
name: implement-task
description: Implementa exactamente la siguiente tarea pendiente de specs/04-tasks.md siguiendo el flujo SDD (dominio y tests antes que UI, verificación completa antes de cerrar).
---

# Implement Task (SDD)

Ejecuta **una única tarea** por invocación siguiendo estos pasos en orden:

1. **Seleccionar tarea:** Lee `specs/04-tasks.md` e identifica la primera tarea sin marcar (`[ ]`), salvo que el usuario indique explícitamente otra.
2. **Cargar solo el contexto necesario:** Lee `specs/01-architecture.md` y únicamente las secciones de `specs/02-mvp-spec.md` / `specs/03-data-contract.md` listadas en esa tarea. Si existe una ambigüedad o conflicto entre specs y código, **detente y pregunta** antes de editar.
3. **Plan mínimo:** Enumera en 3–6 líneas los archivos exactos que crearás o modificarás. No incluyas refactors ajenos ni nuevas dependencias no pedidas en la tarea.
4. **Implementar respetando capas:**
   - Si la tarea toca `src/domain/` o `src/schemas/`, escribe la lógica pura **sin React, sin DOM, sin** `Math.random()` **y sin** `setTimeout`, acompañada de sus tests unitarios.
   - Si la tarea toca `src/ui/`, consume exclusivamente funciones de `src/domain/game/` y `src/schemas/`; no dupliques reglas de Match-3 ni de emisión en componentes.
   - No hardcodees nombres químicos reales ni valores de elementos en `src/`.
5. **Verificar todo antes de cerrar:** Ejecuta la verificación completa (`npm run typecheck && npm test && npm run validate:data && npm run build`). Si algo falla, corrígelo y vuelve a ejecutar hasta obtener código de salida `0`.
6. **Cerrar tarea:** Solo cuando la verificación pase en verde, cambia `[ ]` por `[x]` en esa única tarea dentro de `specs/04-tasks.md` e informa brevemente qué archivos tocaste, qué tests se añadieron y qué resultado dieron los comandos.