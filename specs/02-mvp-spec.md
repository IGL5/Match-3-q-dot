# 02 — Especificación Funcional del MVP 0

Este documento describe **qué** debe hacer la aplicación y **cómo** verificar cada caso borde. Para arquitectura e invariantes internos ver `specs/01-architecture.md`; para esquemas JSON y fórmulas ver `specs/03-data-contract.md`.

## 1. Objetivo y pantalla única

Un único nivel jugable de demostración en una sola pantalla responsive (`100dvh`, sin scroll horizontal), compuesto por 4 bloques de arriba abajo:

1. **Barra superior:** aviso permanente `MODO DEMO — Datos químicos ficticios`, título del nivel, contador de `Movimientos` restantes y botón `Reiniciar`.
2. **Área del núcleo y objetivo:**
   - Esfera central con `coreSlots` huecos alrededor (2–4 según JSON; 3 en MVP 0) donde se muestran los ingredientes equipados.
   - Panel `OBJETIVO` con una muestra circular del color objetivo y una barra/porcentaje de intensidad objetivo (más rango visual de tolerancia o texto `±`).
   - Tarjeta compacta de último intento (visible solo tras un fallo al excitar): comparación `Tu emisión` vs. `Objetivo` + pistas direccionales.
3. **Zona UV e inventario:**
   - Barra de progreso `EXCITACIÓN UV` (`0%`–`100%`) y botón `EXCITAR UV` (deshabilitado si `< 100%`).
   - Bandeja `DESBLOQUEADOS` con los `boardPalette` elementos: los aún no desbloqueados se muestran bloqueados/atenuados; los desbloqueados se pueden pulsar para equipar/desequipar.
4. **Tablero Match-3 (**`6×6`**):** cuadrícula cuadrada (`aspect-square`) con fichas diferenciadas por **color + etiqueta corta + forma/icono** (accesible para daltonismo).

## 2. Requisitos funcionales

- **RF-01 — Arranque determinista:** al cargar o reiniciar, se inicializa el nivel validado con Zod usando una semilla PRNG: `movesLeft = level.maxMoves`, `uvCharge = 0`, `unlockedIds = []`, `equippedIds = []`, `lastExcitation = null`, `phase = 'IDLE'`.
- **RF-02 — Selección e intercambio (Match-3):**
  - Soportar **clic-clic** (seleccionar ficha, luego ficha adyacente ortogonal) y **arrastre/swipe** en ratón o móvil hacia una casilla adyacente.
  - Clic en la misma ficha deselecciona; clic en una ficha no adyacente cambia la selección a esa ficha.
  - Si `movesLeft === 0`, los intentos de swap se ignoran (el tablero queda atenuado/solo lectura).
- **RF-03 — Resolución, desbloqueo y carga UV:**
  - Si el swap no forma ningún run ≥ 3 horizontal o vertical, revierte visualmente y no altera `movesLeft`, `uvCharge` ni `unlockedIds`.
  - Si es válido: `movesLeft` baja en `1`, se resuelve la cascada completa, cada `ElementId` con al menos 1 ficha eliminada se añade a `unlockedIds` (idempotente), y `uvCharge` sube en `min(100, uvCharge + totalClearedTiles * level.uvPerTile)`.
  - Si la estabilización detecta deadlock y ejecuta `reshuffled`, mostrar un aviso breve no bloqueante (`Tablero reorganizado automáticamente`).
- **RF-04 — Montaje del núcleo (**`toggleSlot`**):**
  - Solo disponible en `phase === 'IDLE'` y únicamente para elementos presentes en `unlockedIds`.
  - Si el elemento ya está equipado, se retira de su hueco.
  - Si no está equipado y hay huecos libres, se coloca en el primer hueco libre (respetando `allowDuplicateEquipped`).
  - Si todos los huecos están llenos, la pulsación no altera el estado y emite un breve feedback visual en los huecos (sin bloquear ni mostrar modales).
  - En MVP 0 (`livePreview: false`), cambiar los huecos **no** revela todavía la emisión fluorescente final: el núcleo muestra un estado base apagado con los ingredientes acoplados.
- **RF-05 — Excitación UV (**`exciteCore`**):**
  - El botón `EXCITAR UV` solo está activo en `phase === 'IDLE'` cuando `uvCharge === 100`.
  - Funciona incluso con `0` huecos ocupados (evalúa el núcleo base sin dopantes) y también cuando `movesLeft === 0 && uvCharge === 100`.
  - Pasa a `phase = 'EXCITING'`, reproduce una breve animación de haz UV → emisión del núcleo con el color e intensidad reales calculados, y evalúa contra el objetivo.
  - **Éxito:** `phase = 'WON'`, abre el modal de resultado con: `¡Emisión lograda!`, comparación visual `Tu emisión` vs. `Objetivo`, valores numéricos (`nm` e intensidad `%`), una línea `shortExplanation` por cada elemento equipado (o aviso de «Núcleo base sin modificadores» si estaba vacío), y botón `Reiniciar`.
  - **Fallo:** guarda `lastExcitation` con valores reales y pistas direccionales, aplica `uvCharge = Math.max(0, uvCharge - level.uvPenaltyOnFail)`, y:
    - Si `movesLeft === 0`: `phase = 'LOST'` (ya no quedan movimientos para recargar UV).
    - Si `movesLeft > 0`: vuelve a `phase = 'IDLE'`, conservando tablero, `unlockedIds` y `equippedIds`.
- **RF-06 — Fin por falta de movimientos:**
  - Si tras finalizar `ANIMATING` ocurre `movesLeft === 0 && uvCharge < 100`, la transición termina en `phase = 'LOST'` y muestra un modal simple (`Sin movimientos restantes`) con el último intento (si existe) y botón `Reiniciar`.
  - Nota: en MVP 0, ganar ocurre únicamente mediante `EXCITING → WON` (la transición `ANIMATING → WON` del diagrama general no se usa en MVP 0).
- **RF-07 — Accesibilidad y movimiento reducido:**
  - Controles operables por toque y ratón (`button`, `aria-label` descriptivos en casillas y botones, contraste legible sobre fondo oscuro).
  - Si `prefers-reduced-motion: reduce` está activo, las animaciones de `steps` y `EXCITING` se completan instantáneamente o con transición mínima, manteniendo idéntico estado final.
- **RF-08 — Reinicio:** pulsar `Reiniciar` en cualquier estado (`IDLE`, `WON`, `LOST`) restablece el nivel completo con una nueva semilla PRNG y vuelve a `IDLE`.

## 3. Criterios de aceptación (Dado / Cuando / Entonces)

### Tablero Match-3 y carga de energía

- **CA-01 (Arreglo inicial válido):**
  - *Dado* que se inicia o reinicia el nivel demo,
  - *Cuando* finaliza `createBoard`,
  - *Entonces* no existe ningún trío inicial en el tablero, existe al menos 1 swap válido, `uvCharge === 0`, `unlockedIds` está vacío y el aviso `MODO DEMO — Datos químicos ficticios` es visible.
- **CA-02 (Swap inválido):**
  - *Dado* `phase === 'IDLE'` y `movesLeft === 15`,
  - *Cuando* el usuario intercambia dos fichas adyacentes que no producen un run ≥ 3,
  - *Entonces* el intercambio revierte, `movesLeft` sigue en `15`, `uvCharge` no cambia y `unlockedIds` no cambia.
- **CA-03 (Swap válido con cascada):**
  - *Dado* `phase === 'IDLE'`, `movesLeft === 15` y `uvCharge === 0`,
  - *Cuando* un swap válido provoca una eliminación de 3 fichas de `el_alpha` seguida de una cascada de 3 fichas de `el_beta` (6 fichas totales, con `uvPerTile = 9`),
  - *Entonces* `movesLeft` pasa a `14`, `uvCharge` pasa a `54`, `unlockedIds` contiene `['el_alpha', 'el_beta']`, `findMatches(finalBoard)` está vacío y la UI solo vuelve a `IDLE` al terminar la animación de pasos.
- **CA-04 (Tope de UV):**
  - *Dado* `uvCharge === 95`,
  - *Cuando* un swap elimina 3 fichas más,
  - *Entonces* `uvCharge` queda exactamente en `100` (nunca `> 100`) y `EXCITAR UV` pasa a habilitado.
- **CA-05 (Bloqueo de input durante animaciones):**
  - *Dado* `phase === 'ANIMATING'` o `phase === 'EXCITING'`,
  - *Cuando* el usuario hace clic rápido en el tablero, en la bandeja o en `EXCITAR UV`,
  - *Entonces* esos eventos se ignoran sin alterar estado ni encolar acciones posteriores.
- **CA-06 (Deadlock tras cascada):**
  - *Dado* que una cascada deja `findValidMoves(board).length === 0`,
  - *Cuando* concluye la resolución síncrona,
  - *Entonces* el motor añade un paso `reshuffled` con un tablero válido (`0` matches y `≥ 1` movimiento) sin modificar `movesLeft`, `uvCharge`, `unlockedIds` ni `equippedIds`.

### Núcleo, excitación y fin de partida

- **CA-07 (Intentar equipar elemento bloqueado o huecos llenos):**
  - *Dado* `el_gamma` no está en `unlockedIds`,
  - *Cuando* el usuario intenta pulsarlo en la bandeja,
  - *Entonces* permanece deshabilitado y no entra al núcleo.
  - *Dado* `coreSlots === 3` con los 3 huecos ocupados y un cuarto elemento `el_delta` desbloqueado,
  - *Cuando* el usuario pulsa `el_delta`,
  - *Entonces* `equippedIds` no cambia; si pulsa uno ya equipado, se retira dejando 1 hueco libre.
- **CA-08 (Excitación UV errónea con movimientos restantes):**
  - *Dado* `phase === 'IDLE'`, `uvCharge === 100`, `movesLeft === 10`, `equippedIds = ['el_epsilon']`,
  - *Cuando* el usuario pulsa `EXCITAR UV`,
  - *Entonces* se muestra la emisión real (`490 nm`, `20%`) junto al objetivo (`540 nm`, `90%`) con pistas direccionales `higher` para longitud de onda e intensidad, `uvCharge` baja a `65` (`100 - 35`), `movesLeft` sigue en `10`, se conservan `unlockedIds` y `equippedIds`, y tras la animación vuelve a `IDLE`.
- **CA-09 (Excitación UV exitosa):**
  - *Dado* `phase === 'IDLE'`, `uvCharge === 100` y `equippedIds = ['el_alpha', 'el_beta']`,
  - *Cuando* el usuario pulsa `EXCITAR UV`,
  - *Entonces* `computeEmission` devuelve `540 nm` y `90%` (dentro de tolerancia), `phase` pasa a `'WON'` y el modal muestra la explicación de `el_alpha` y `el_beta` leída de `data/elements.mock.json`.
- **CA-10 (Último movimiento que completa UV al 100%):**
  - *Dado* `movesLeft === 1` y `uvCharge === 85`,
  - *Cuando* el usuario hace un swap válido que eleva `uvCharge` a `100` y deja `movesLeft === 0`,
  - *Entonces* **no** pierde inmediatamente: entra en `IDLE` con el tablero bloqueado, pudiendo ajustar huecos y pulsar `EXCITAR UV`. Si acierta → `WON`; si falla → `LOST`.
- **CA-11 (Derrota al agotar movimientos sin UV completa):**
  - *Dado* `movesLeft === 1` y `uvCharge === 20`,
  - *Cuando* un swap válido deja `movesLeft === 0` y `uvCharge === 47` (`< 100`),
  - *Entonces* al acabar `ANIMATING`, `phase` pasa a `'LOST'` y aparece el botón `Reiniciar`.

## 4. Mensajes de pistas direccionales (UI en español)

| Campo            | Valor      | Texto en UI                    |
|------------------|------------|--------------------------------|
| `wavelengthHint` | `'ok'`     | `Color en rango`               |
| `wavelengthHint` | `'higher'` | `Desplaza hacia el rojo (+nm)` |
| `wavelengthHint` | `'lower'`  | `Desplaza hacia el azul (−nm)` |
| `intensityHint`  | `'ok'`     | `Intensidad en rango`          |
| `intensityHint`  | `'higher'` | `Aumenta la intensidad`        |
| `intensityHint`  | `'lower'`  | `Reduce la intensidad`         |
