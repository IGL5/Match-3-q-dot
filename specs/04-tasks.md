# 04 — Plan de Implementación Atómico (MVP 0)

Ejecuta **una sola tarea por sesión/paso**, en orden estricto. No pases a la siguiente hasta que todos los criterios de verificación de la tarea actual estén en verde y la casilla quede marcada `[x]`.

---

## [ ] T1 — Scaffolding, esquemas Zod y datos mock

**Referencias:** `CLAUDE.md`, `specs/01-architecture.md` (§1, §7, §8), `specs/03-data-contract.md` (§2, §3, §4 reglas 1–5).

**Entregables:**

- Proyecto Vite + React + TypeScript con `strict: true` y `noUncheckedIndexedAccess: true` en `tsconfig.json`.
- Tailwind CSS, Vitest, Zod y `tsx` instalados.
- Scripts en `package.json`:
  - `typecheck`: `tsc --noEmit`
  - `test`: `vitest run`
  - `validate:data`: `tsx scripts/validate-data.ts`
  - `build`: `vite build`
- Carpetas creadas: `data/`, `src/schemas/`, `src/domain/{match3,emission,game}/`, `src/ui/`, `scripts/`.
- Copiar los JSON de referencia de `specs/03-data-contract.md` a `data/elements.mock.json` y `data/levels.mock.json`.
- `src/schemas/elements.schema.ts` y `src/schemas/levels.schema.ts` (más tipos exportados inferidos con `z.infer`).
- `scripts/validate-data.ts` implementando por ahora las **reglas 1–5** de `specs/03-data-contract.md` §4 (esquemas, IDs únicos, referencias cruzadas, `emissionBounds`, `coreSlots` y duplicados). Dejar un `// TODO(T2)` explícito para añadir las reglas 6–7 al existir `src/domain/emission/`.
- Tests en `src/schemas/__tests__/` comprobando carga válida de los mocks y rechazo ante IDs duplicados, paleta `< 5`, `referenceSolutionIds.length > coreSlots` e IDs inexistentes.

**Hecho cuando:** `npm run typecheck && npm test && npm run validate:data && npm run build` termina con código `0` y no hay lógica de juego ni nombres químicos en `src/`.

---

## [ ] T2 — Motor de emisión puro y validación completa de datos

**Referencias:** `specs/01-architecture.md` (§1, §6), `specs/03-data-contract.md` (§1, §4 reglas 6–7).

**Entregables:**

- `src/domain/emission/computeEmission.ts`: estrategia `additive_clamped` orden-independiente (suma de deltas + `clamp` único al final).
- `src/domain/emission/evaluateEmission.ts`: calcula `wavelengthDiff`, `intensityDiff`, `wavelengthHint`, `intensityHint` (`'ok' | 'higher' | 'lower'`) y `matched`.
- `src/domain/emission/spectrumToColor.ts`: interpolación pura `(wavelengthNm, intensity) -> { hex, glowOpacity }` independiente de `ElementId`.
- Activar las **reglas 6 y 7** en `scripts/validate-data.ts` llamando a `computeEmission` y `evaluateEmission` (la solución de referencia resuelve el nivel; `coreBase` solo no lo resuelve).
- Tests unitarios en `src/domain/emission/__tests__/`:
  - `coreBase` solo (`450 nm`, `40%`) → `matched: false`.
  - Solución exacta (`el_alpha`, `el_beta`) → `540 nm`, `90%`, `matched: true`.
  - Solución alternativa (`el_alpha`, `el_delta`, `el_epsilon`) → `540 nm`, `85%`, `matched: true`.
  - Conmutatividad (mismo resultado independiente del orden de `equippedElements`).
  - Clamping en bordes `[400, 700]` y `[0, 100]` sin aplicar clamp intermedio antes de sumar todos los deltas.
  - Fallo `el_epsilon` (`490 nm`, `20%`) → `wavelengthHint: 'higher'`, `intensityHint: 'higher'` (CA-08).
  - `spectrumToColor` cubre todas las bandas (`400..700 nm`) y `intensity = 0` vs `100`.

**Hecho cuando:** `npm run typecheck && npm test && npm run validate:data && npm run build` pasa al 100%.

---

## [ ] T3 — Motor Match-3 puro con PRNG inyectable

**Referencias:** `specs/01-architecture.md` (§1, §2, §3, §4 completo), `specs/02-mvp-spec.md` (CA-01, CA-02, CA-03, CA-06).

**Entregables:**

- `src/domain/match3/rng.ts`: `createSeededRng(seed: number)` (prohibido `Math.random()`).
- `src/domain/match3/types.ts`: `Board`, `Coord`, `ResolutionStep` (unión discriminada: `matched`, `cleared`, `dropped`, `refilled`, `reshuffled`), `ResolveSwapResult`.
- `src/domain/match3/board.ts`: `createBoard`, `isAdjacent`, `findMatches`, `findValidMoves`, `reshuffleBoard`, `resolveSwap`.
  - Límites defensivos (`MAX_ATTEMPTS = 200` en generación/barajado y tope de cascadas; nunca `while (true)`).
  - Todas las funciones son puras e inmutables.
  - Tras cada cascada estabilizada, si `findValidMoves(board).length === 0`, añade paso `reshuffled`.
- Tests en `src/domain/match3/__tests__/` verificando **todos** los invariantes 1–8 de `specs/01-architecture.md`:
  - Generación válida en **≥ 50 semillas** (dimensiones `6×6`, sin `null`/`undefined`, solo IDs en paleta, `0` matches iniciales, `≥ 1` movimiento válido).
  - `isAdjacent` ortogonal estricta y límites de matriz.
  - Inmutabilidad de `board` en `resolveSwap` y `reshuffleBoard`.
  - Swap inválido devuelve `valid: false`, `steps: []`, tablero intacto.
  - Swap válido con cascada devuelve secuencia ordenada de `steps`, `clearedByElement` exacto y `findMatches(finalBoard).length === 0`.
  - Simulación determinista de partidas multi-swap con ≥ 50 semillas comprobando que ningún estado final viola invariantes.
  - Test explícito de recuperación ante deadlock (tablero forzado sin movimientos válidos → `reshuffled` con `0` matches y `≥ 1` movimiento).

**Hecho cuando:** los 8 invariantes tienen tests explícitos en verde y no existe `Math.random`, `setTimeout` ni imports de React/DOM en `src/domain/match3/`.

---

## [ ] T4 — Estado global y transiciones puras del juego

**Referencias:** `specs/01-architecture.md` (§1, §5), `specs/02-mvp-spec.md` (RF-01 a RF-06, RF-08, CA-01 a CA-11).

**Entregables:**

- `src/domain/game/types.ts`: `UiPhase` (`'IDLE' | 'ANIMATING' | 'EXCITING' | 'WON' | 'LOST'`), `GameState`, `LastExcitation`.
- `src/domain/game/gameActions.ts`: funciones puras `createInitialGameState`, `applySwap`, `toggleSlot`, `exciteCore`, `finishAnimating`, `finishExciting`, `resetLevel`.
  - `applySwap` ignora llamadas si `phase !== 'IDLE'` o `movesLeft === 0`; si es válido descuenta `1` movimiento, desbloquea IDs con conteo `> 0`, suma `uvCharge = Math.min(100, uvCharge + totalCleared * uvPerTile)` y pasa a `ANIMATING` conservando los `steps` y `wasReshuffled`.
  - `finishAnimating`: si `movesLeft === 0 && uvCharge < 100` → `'LOST'`; en caso contrario → `'IDLE'` (garantizando CA-10).
  - `toggleSlot`: respeta `IDLE`, `unlockedIds`, `coreSlots` y `allowDuplicateEquipped`.
  - `exciteCore`: exige `phase === 'IDLE' && uvCharge === 100`, funciona con `0` huecos ocupados, calcula resultado con `computeEmission` + `evaluateEmission`, pasa a `'EXCITING'`.
  - `finishExciting`: si `matched` → `'WON'`; si falla → guarda `lastExcitation`, aplica `uvCharge = Math.max(0, uvCharge - uvPenaltyOnFail)` y pasa a `'LOST'` si `movesLeft === 0`, o a `'IDLE'` si `movesLeft > 0`.
- Tests en `src/domain/game/__tests__/` cubriendo todos los criterios CA-01 a CA-11 y el bloqueo de acciones fuera de `IDLE`.

**Hecho cuando:** `npm run typecheck && npm test && npm run validate:data && npm run build` pasa sin fallos.

---

## [ ] T5 — Controlador fino y UI funcional completa

**Referencias:** `CLAUDE.md`, `specs/01-architecture.md` (§1, §5, §8), `specs/02-mvp-spec.md` (§1, §2, §4).

**Entregables:**

- `src/ui/hooks/useGameController.ts`: valida `elements.mock.json` y `levels.mock.json` con Zod en runtime (sin `as`), gestiona semilla PRNG, invoca funciones puras de `src/domain/game/` y controla el paso temporal de `ANIMATING` / `EXCITING`.
- Componentes en `src/ui/components/` (solo renderizado y dispatch de acciones):
  - `TopBar`: banner permanente `MODO DEMO — Datos químicos ficticios`, título del nivel, `Movimientos` restantes y botón `Reiniciar`.
  - `CorePanel`: núcleo SVG (estado base apagado mientras `livePreview === false`), `coreSlots` huecos interactivos/indicativos, muestra `OBJETIVO` (color hex + barra de intensidad + tolerancias `±`) y tarjeta compacta de `lastExcitation` con los textos exactos de `specs/02-mvp-spec.md` §4.
  - `UvAndTray`: barra `EXCITACIÓN UV` (`0%`–`100%`), botón `EXCITAR UV` deshabilitado si `< 100%` o `phase !== 'IDLE'`, y bandeja `DESBLOQUEADOS` (elementos bloqueados atenuados, desbloqueados pulsables).
  - `Match3Board`: cuadrícula `6×6` cuadrada (`aspect-square`), fichas diferenciadas por `tileColor` + `shortCode` + `tileShape` SVG. Soporta clic-clic (con deselección/cambio de selección) y swipe/arrastre por Pointer Events.
  - `ResultModal`: modales para `WON` (comparación visual, `nm` e intensidad `%`, `shortExplanation` por elemento equipado o aviso de núcleo base sin modificadores, botón `Reiniciar`) y `LOST` (último intento si existe + `Reiniciar`).
- Layout `100dvh` sin scroll horizontal en viewport móvil (`390×844`) y escritorio (`1280×800`).

**Hecho cuando:** el flujo completo se puede jugar de principio a fin sin errores de consola y pasa `typecheck`, `test`, `validate:data` y `build`.

---

## [ ] T6 — Animaciones ligeras, feedback y accesibilidad

**Referencias:** `specs/02-mvp-spec.md` (RF-03, RF-04, RF-07).

**Entregables:**

- Reproducción visual secuencial de `steps` (`matched` → `cleared` → `dropped` → `refilled` → `reshuffled`) mediante transiciones CSS/SVG ligeras, con aviso breve no bloqueante `Tablero reorganizado automáticamente` cuando haya `reshuffled`.
- Feedback visual breve en swap inválido (rebote/regreso a posición original) y al pulsar ingrediente cuando todos los huecos están llenos (pulso/vibración en los huecos).
- Animación en `EXCITING`: haz violeta UV hacia el núcleo y resplandor fluorescente usando `spectrumToColor(wavelengthNm, intensity)`.
- Soporte real de `prefers-reduced-motion: reduce` (resolución instantánea manteniendo idéntico estado final).
- Revisión de `aria-label`, foco visible de teclado y contraste legible en todos los controles y fichas.

**Hecho cuando:** pasa `npm run typecheck && npm test && npm run validate:data && npm run build` y los tests de dominio siguen intactos.