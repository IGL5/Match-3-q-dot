# 01 — Arquitectura e Invariantes Técnicos

Este documento define las fronteras arquitectónicas y los invariantes no negociables del MVP 0. Cualquier cambio que viole una de estas reglas se considera un bug, aunque la interfaz «parezca funcionar».

## 1. Separación en 4 capas y regla de dependencias

Las dependencias apuntan **siempre hacia dentro** (nunca en sentido inverso):

```text
data/*.json ──► src/schemas/ ◄── src/domain/ ◄── src/ui/
```

| Capa         | Ubicación                            | Permitido importar                                      | PROHIBIDO importar                                                                               |
|--------------|--------------------------------------|---------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **Datos**    | `data/`                              | Nada (JSON estático)                                    | Código TypeScript                                                                                |
| **Esquemas** | `src/schemas/`                       | `zod`                                                   | React, DOM, `src/domain/`, `src/ui/`                                                             |
| **Dominio**  | `src/domain/{match3,emission,game}/` | TypeScript puro, `src/schemas/` (tipos)                 | React, APIs del DOM (`window`, `document`), `setTimeout`, `requestAnimationFrame`, `Math.random` |
| **UI**       | `src/ui/`                            | React, Tailwind, `src/domain/`, `src/schemas/`, `data/` | Implementar lógica de detección de tríos, gravedad, deadlock o cálculo de emisión                |

### Responsabilidad exacta de cada módulo de dominio

- `src/domain/match3/`: opera sobre una matriz `Board` de `rows × cols` con IDs de tipo de ficha (`ElementId[]` obtenidos del nivel, nunca strings fijos). Incluye generación, validación de swaps, detección de matches, gravedad, relleno, detector de movimientos válidos y barajado.
- `src/domain/emission/`: calcula la emisión resultante `(wavelengthNm, intensity)` a partir del núcleo base y los elementos equipados en sus huecos, evalúa si cae dentro de la tolerancia del objetivo y devuelve pistas direccionales (`wavelengthDelta`, `intensityDelta`) y color de renderizado (`hex`).
- `src/domain/game/`: estado completo del nivel (`GameState`) y transiciones puras (`applySwap`, `toggleSlot`, `exciteCore`, `resetLevel`). Decide cuándo se descuentan movimientos, cómo sube la barra UV, qué elementos se desbloquean y si se gana o pierde.

## 2. Aleatoriedad determinista (PRNG inyectable)

- **Prohibido** `Math.random()` **en** `src/domain/`**.**
- Toda función que genere, rellene o baraje un tablero recibe una función `rng: () => number` (rango `[0, 1)`) o un objeto PRNG con semilla (`createSeededRng(seed: number)`).
- En producción (`src/ui/`), la semilla se inicializa una vez al cargar/reiniciar el nivel. En tests unitarios, las semillas son fijas y reproducibles.

## 3. Contrato síncrono entre lógica y animación

El motor Match-3 **no** gestiona tiempos ni frames.

- Al ejecutar un swap válido, `resolveSwap(board, a, b, palette, rng)` devuelve de forma **síncrona e instantánea**:
  - `valid: boolean`
  - `finalBoard: Board`
  - `steps: ResolutionStep[]` (secuencia ordenada de eventos discretos: `matched`, `cleared`, `dropped`, `refilled` y, si aplica, `reshuffled`)
  - `clearedByElement: Record<ElementId, number>` (conteo total para desbloquear bandeja y cargar barra UV)
- `src/ui/` reproduce `steps` en secuencia visual a la velocidad que quiera (CSS/SVG), pero el estado real final siempre proviene de `finalBoard`.
- Si `src/ui/` salta o desactiva animaciones (p. ej. `prefers-reduced-motion` o tests), el resultado del juego es exactamente el mismo.

## 4. Invariantes obligatorios del Match-3

Todos los puntos siguientes **deben** tener tests unitarios explícitos en `src/domain/match3/__tests__/` ejecutados sobre múltiples semillas (mínimo 50 semillas para tests de generación y juego simulado):

1. **Integridad de dimensiones y celdas:** después de cualquier operación pública (`createBoard`, `resolveSwap`, `reshuffleBoard`), `board` tiene exactamente `rows × cols` celdas; ninguna celda es `null`, `undefined` ni contiene un `ElementId` fuera de la paleta activa del nivel.
2. **Estado inicial limpio y jugable:** `createBoard` garantiza simultáneamente:
   - `findMatches(board).length === 0` (cero tríos iniciales).
   - `findValidMoves(board).length >= 1` (al menos un movimiento válido).
3. **Adyacencia ortogonal estricta:** `isAdjacent(a, b)` solo es `true` cuando `|a.row - b.row| + |a.col - b.col| === 1` y ambas coordenadas están dentro de límites.
4. **Inmutabilidad:** ninguna función de `src/domain/` muta el `board` o `GameState` de entrada; siempre devuelve nuevas estructuras.
5. **Swap inválido = no-op:** si el intercambio de `a` y `b` no genera al menos un match de longitud ≥ 3 (horizontal o vertical), `resolveSwap` devuelve `valid: false`, el tablero original intacto, `steps: []`, 0 movimientos consumidos, 0 desbloqueos y 0 carga UV.
6. **Conservación e idempotencia tras cascada:** al finalizar `resolveSwap`, `findMatches(finalBoard).length === 0`.
7. **Límite de seguridad en cascadas y generación:**
   - Bucles de generación y barajado usan un máximo de intentos acotado (p. ej. `MAX_ATTEMPTS = 200`) seguido de un fallback constructivo determinista o un `Error` explícito — **nunca** `while (true)`.
   - El bucle de resolución de cascadas tiene un tope defensivo documentado para evitar cuelgues ante datos corruptos.
8. **Recuperación ante deadlock:** tras estabilizar cada cascada, si `findValidMoves(board).length === 0`, se ejecuta `reshuffleBoard` manteniendo los invariantes (1) y (2), preservando el conteo de cada ficha o respetando la paleta, y **sin alterar** movimientos restantes, barra UV, bandeja desbloqueada ni huecos del núcleo.

## 5. Máquina de estados de interacción (bloqueo de input)

La capa `src/ui/` mantiene explícitamente una fase finita (`UiPhase`):

```text
IDLE ──(swap)──► ANIMATING ──(fin cola steps)──► IDLE | WON | LOST
IDLE ──(excite)──► EXCITING ──(fin animación)──► WON | IDLE | LOST
```

- Solo en `IDLE` se aceptan clics/swaps en el tablero, cambios en los huecos del núcleo y el botón «Excitar UV».
- En `ANIMATING` y `EXCITING`, cualquier entrada sobre el tablero o botones de acción se **ignora silenciosamente** (sin encolar clics) para evitar corrupción de estado por pulsaciones rápidas.
- En `WON` y `LOST`, solo se habilitan las acciones de fin de partida (`Reiniciar` / cierre del modal).

## 6. Arquitectura extensible del modelo de emisión

- `computeEmission(coreBase, equippedElements, strategy)` recibe una estrategia pura intercambiables:
  - En MVP 0 se implementa únicamente la estrategia `additive_clamped` (detallada en `specs/03-data-contract.md`), con salida acotada al rango válido de longitud de onda e intensidad `[0, 100]`.
  - Ningún componente fuera de `src/domain/emission/` asume que los efectos son lineales o aditivos, de modo que en Fase 2 pueda introducirse una estrategia no lineal (p. ej. interacciones híbridas o defectos acoplados) sin modificar `match3/` ni `ui/`.
- El mapeo `wavelengthNm + intensity → color hex` vive en una función pura de utilidad visual (`spectrumToColor`), completamente independiente de los IDs de los elementos.

## 7. Validación de datos y contratos

- `data/*.json` se valida en **dos momentos**:
  1. **Build/CI/CLI (**`npm run validate:data`**):** falla con código de salida `!= 0` y mensaje claro si el JSON incumple el esquema Zod o si un nivel no es resolvible.
  2. **Carga en runtime:** parsea con el mismo esquema Zod (`safeParse` / `parse`); nunca hacer casts `as ElementConfig[]` sin validar.
- **Invariante de resolvibilidad de nivel:** la paleta del nivel tiene al menos **5 tipos de ficha** (para evitar bucles de cascada y garantizar variedad), todos los IDs referenciados por la solución objetivo existen en `elements.mock.json` y en la paleta del tablero, y el número de elementos requeridos cabe en `coreSlots`.

## 8. Convenciones de código y UI

- TypeScript con `strict: true`, `noUncheckedIndexedAccess: true` y `switch` exhaustivos sobre uniones discriminadas (`UiPhase`, tipos de `ResolutionStep`).
- Un único viewport móvil/escritorio sin scroll horizontal; el tablero ocupa un tamaño cuadrado proporcionado (`aspect-square`).
- No incluir lógica compleja ni estado de dominio en hooks dispersos: `useGameController` actúa como adaptador fino que invoca funciones puras de `src/domain/game/` y reproduce la cola de animación.
- Pruebas con Vitest centradas en `src/domain/` y `src/schemas/`; no se requieren tests E2E pesados en MVP 0.