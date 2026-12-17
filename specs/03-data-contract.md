# 03 — Contrato de Datos y Modelo de Emisión (MVP 0)

Este documento fija el contrato exacto entre la capa de datos (`data/*.json`), los esquemas Zod (`src/schemas/`) y la lógica pura (`src/domain/emission/`). **Cualquier cambio científico futuro debe entrar por estos archivos JSON**, no editando lógica en `src/`.

## 1. Modelo de emisión (`additive_clamped`)

### Límites globales

- `wavelengthNm`: rango entero/numérico acotado a `[400, 700]` (nm).
- `intensity`: rango numérico acotado a `[0, 100]` (%).

### Regla de cálculo (orden-independiente / conmutativa)

Para garantizar que el orden en que el jugador coloca los ingredientes en los huecos **no** altere el resultado en MVP 0, se **suman todos los deltas primero y se aplica** `clamp` **una única vez al final**:

```text
rawWavelength = coreBase.wavelengthNm + sum(el.wavelengthDelta for el in equippedElements)
rawIntensity  = coreBase.intensity    + sum(el.intensityDelta  for el in equippedElements)

wavelengthNm  = clamp(rawWavelength, bounds.wavelengthMin, bounds.wavelengthMax)
intensity     = clamp(rawIntensity,  bounds.intensityMin,  bounds.intensityMax)
```

- Con `equippedElements = []`, el resultado es el estado base `coreBase` (acotado).
- Las estrategias futuras (p. ej. no lineales o híbridas de Fase 2) añadirán un nuevo literal a `emissionStrategy` sin cambiar el resto de módulos.

### Evaluación contra objetivo

```text
wavelengthDiff = target.wavelengthNm - result.wavelengthNm   // + si falta subir nm
intensityDiff  = target.intensity    - result.intensity      // + si falta subir %

wavelengthHint = |wavelengthDiff| <= target.wavelengthTolerance
                   ? 'ok'
                   : (wavelengthDiff > 0 ? 'higher' : 'lower')

intensityHint  = |intensityDiff| <= target.intensityTolerance
                   ? 'ok'
                   : (intensityDiff > 0 ? 'higher' : 'lower')

matched = (wavelengthHint === 'ok') && (intensityHint === 'ok')
```

### Mapeo espectro → color visual (`spectrumToColor`)

Función pura en `src/domain/emission/` que traduce `(wavelengthNm, intensity)` a color hex y opacidad/brillo para el núcleo y la muestra objetivo:

| Rango (wavelengthNm) | Banda visual aproximada | Referencia de interpolación       |
|----------------------|-------------------------|-----------------------------------|
| `400 – 449 nm`       | Violeta / azul profundo | `#6D28D9` → `#2563EB`             |
| `450 – 494 nm`       | Azul / cian             | `#2563EB` → `#06B6D4`             |
| `495 – 569 nm`       | Verde                   | `#06B6D4` → `#22C55E` → `#84CC16` |
| `570 – 594 nm`       | Amarillo                | `#84CC16` → `#EAB308`             |
| `595 – 629 nm`       | Naranja                 | `#EAB308` → `#F97316`             |
| `630 – 700 nm`       | Rojo                    | `#F97316` → `#EF4444`             |

- La `intensity` (`0–100`) modula el brillo/opacidad del halo fluorescente en la UI (p. ej. `0` = núcleo apagado grisáceo; `100` = fluorescencia plena), sin modificar el tono base de `wavelengthNm`.

## 2. Esquema de `data/elements.mock.json` (`src/schemas/elements.schema.ts`)

| Campo                         | Tipo Zod                                                                 | Restricción / propósito                                                                            |
|-------------------------------|--------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `schemaVersion`               | `literal(1)`                                                             | Permite migrar datos en Fase 2.                                                                    |
| `isMockData`                  | `boolean`                                                                | En MVP 0 es `true`; la UI muestra el aviso demo si es `true`.                                      |
| `emissionBounds`              | `{ wavelengthMin, wavelengthMax, intensityMin, intensityMax }`           | `wavelengthMin < wavelengthMax`, `intensityMin < intensityMax`. Por defecto `400..700` y `0..100`. |
| `elements`                    | `ElementConfig[]`                                                        | Mínimo 5 elementos, `id` únicos.                                                                   |
| `elements[].id`               | `string` (`/^[a-z0-9_]+$/`)                                              | Identificador estable independiente del texto visible.                                             |
| `elements[].label`            | `string` (1..24 chars)                                                   | Nombre visible en UI (ficticio en MVP 0).                                                          |
| `elements[].shortCode`        | `string` (1..3 chars)                                                    | Símbolo corto dentro de la ficha Match-3 (p. ej. `M1` o `A`).                                      |
| `elements[].category`         | `enum` (`'core' \\| 'dopant' \| 'surface' \| 'defect' \| 'molecular'`)   | Categoría semántica (preparado para reglas futuras).                                               |
| `elements[].tileColor`        | `string` (`/^#[0-9A-Fa-f]{6}$/`)                                         | Color de la ficha en el tablero (independiente del color emitido).                                 |
| `elements[].tileShape`        | `enum` (`'circle' \\| 'diamond' \| 'hexagon' \| 'triangle' \| 'square'`) | Diferenciación geométrica accesible (daltonismo).                                                  |
| `elements[].wavelengthDelta`  | `number`                                                                 | Desplazamiento en `nm` (positivo = hacia rojo, negativo = hacia azul).                             |
| `elements[].intensityDelta`   | `number`                                                                 | Cambio de intensidad en puntos porcentuales (`-100..100`).                                         |
| `elements[].shortExplanation` | `string` (1..140 chars)                                                  | Frase breve mostrada al acertar en el modal final.                                                 |

### Contenido de referencia para `data/elements.mock.json`

```json
{
  "schemaVersion": 1,
  "isMockData": true,
  "emissionBounds": {
    "wavelengthMin": 400,
    "wavelengthMax": 700,
    "intensityMin": 0,
    "intensityMax": 100
  },
  "elements": [
    {
      "id": "el_alpha",
      "label": "Modulador A",
      "shortCode": "A",
      "category": "dopant",
      "tileColor": "#3B82F6",
      "tileShape": "circle",
      "wavelengthDelta": 75,
      "intensityDelta": 30,
      "shortExplanation": "[DEMO] Modulador A desplaza la emisión +75 nm y aporta +30% de intensidad."
    },
    {
      "id": "el_beta",
      "label": "Modulador B",
      "shortCode": "B",
      "category": "surface",
      "tileColor": "#10B981",
      "tileShape": "diamond",
      "wavelengthDelta": 15,
      "intensityDelta": 20,
      "shortExplanation": "[DEMO] Modulador B ajusta +15 nm y refuerza la intensidad en +20%."
    },
    {
      "id": "el_gamma",
      "label": "Modulador C",
      "shortCode": "C",
      "category": "dopant",
      "tileColor": "#F59E0B",
      "tileShape": "hexagon",
      "wavelengthDelta": 130,
      "intensityDelta": 10,
      "shortExplanation": "[DEMO] Modulador C desplaza fuertemente (+130 nm) con +10% de intensidad."
    },
    {
      "id": "el_delta",
      "label": "Modulador D",
      "shortCode": "D",
      "category": "surface",
      "tileColor": "#A855F7",
      "tileShape": "triangle",
      "wavelengthDelta": -25,
      "intensityDelta": 35,
      "shortExplanation": "[DEMO] Modulador D corrige −25 nm hacia el azul y suma +35% de intensidad."
    },
    {
      "id": "el_epsilon",
      "label": "Modulador E",
      "shortCode": "E",
      "category": "defect",
      "tileColor": "#EF4444",
      "tileShape": "square",
      "wavelengthDelta": 40,
      "intensityDelta": -20,
      "shortExplanation": "[DEMO] Modulador E mueve +40 nm pero reduce la intensidad en −20%."
    }
  ]
}
```

## 3. Esquema de `data/levels.mock.json` (`src/schemas/levels.schema.ts`)

| Campo                              | Tipo Zod                                                               | Restricción / propósito                                                                          |
|------------------------------------|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| `schemaVersion`                    | `literal(1)`                                                           | Versión del formato de niveles.                                                                  |
| `levels`                           | `LevelConfig[]`                                                        | Mínimo 1 nivel, `id` únicos.                                                                     |
| `levels[].id`                      | `string` (`/^[a-z0-9-]+$/`)                                            | Identificador único del nivel.                                                                   |
| `levels[].title`                   | `string` (1..40 chars)                                                 | Nombre visible en la barra superior.                                                             |
| `levels[].boardRows` / `boardCols` | `int` (`5..9`)                                                         | `6` y `6` en MVP 0.                                                                              |
| `levels[].boardPalette`            | `string[]` (min `5`, únicos)                                           | `ElementId` activos en el tablero (todos deben existir en `elements.mock.json`).                 |
| `levels[].maxMoves`                | `int` (`>= 1`)                                                         | Movimientos totales permitidos.                                                                  |
| `levels[].uvPerTile`               | `number` (`> 0 && <= 100`)                                             | Carga añadida por cada ficha eliminada en Match-3.                                               |
| `levels[].uvPenaltyOnFail`         | `number` (`> 0 && <= 100`)                                             | Porcentaje restado a `uvCharge` si falla `EXCITAR UV`.                                           |
| `levels[].coreSlots`               | `int` (`1..4`)                                                         | Número de huecos alrededor del núcleo (`3` en MVP 0).                                            |
| `levels[].allowDuplicateEquipped`  | `boolean`                                                              | `false` en MVP 0 (cada elemento desbloqueado se equipa una vez).                                 |
| `levels[].livePreview`             | `boolean`                                                              | `false` en MVP 0 (la emisión real se revela al pulsar `EXCITAR UV`).                             |
| `levels[].emissionStrategy`        | `literal('additive_clamped')`                                          | Estrategia de cálculo del dominio.                                                               |
| `levels[].coreBase`                | `{ label, wavelengthNm, intensity }`                                   | Estado base del núcleo sin modificadores.                                                        |
| `levels[].target`                  | `{ wavelengthNm, wavelengthTolerance, intensity, intensityTolerance }` | Objetivo y tolerancias (`>= 0`).                                                                 |
| `levels[].referenceSolutionIds`    | `string[]`                                                             | Al menos una solución válida verificada por `validate:data` (no se muestra al jugador en MVP 0). |
| `levels[].guidedSlotIds`           | `string[]` (opcional)                                                  | Reservado para niveles guiados de Fase 1; omitido en MVP 0.                                      |

### Contenido de referencia para `data/levels.mock.json`

```json
{
  "schemaVersion": 1,
  "levels": [
    {
      "id": "demo-01",
      "title": "Demo 1 — Prueba de Emisión",
      "boardRows": 6,
      "boardCols": 6,
      "boardPalette": ["el_alpha", "el_beta", "el_gamma", "el_delta", "el_epsilon"],
      "maxMoves": 15,
      "uvPerTile": 9,
      "uvPenaltyOnFail": 35,
      "coreSlots": 3,
      "allowDuplicateEquipped": false,
      "livePreview": false,
      "emissionStrategy": "additive_clamped",
      "coreBase": {
        "label": "Núcleo base (demo)",
        "wavelengthNm": 450,
        "intensity": 40
      },
      "target": {
        "wavelengthNm": 540,
        "wavelengthTolerance": 10,
        "intensity": 90,
        "intensityTolerance": 8
      },
      "referenceSolutionIds": ["el_alpha", "el_beta"]
    }
  ]
}
```

### Verificación matemática del ejemplo `demo-01`

- Núcleo base solo: `450 nm`, `40%` → fuera de objetivo (`540 ± 10 nm`, `90 ± 8%`).
- `referenceSolutionIds` (`el_alpha` + `el_beta`): `450 + 75 + 15 = 540 nm`, `40 + 30 + 20 = 90%` → **acierto exacto**.
- Solución alternativa válida de 3 piezas (`el_alpha` + `el_delta` + `el_epsilon`): `450 + 75 - 25 + 40 = 540 nm`, `40 + 30 + 35 - 20 = 85%` → también dentro de tolerancia (`90 ± 8%`).

## 4. Reglas de `npm run validate:data` (`scripts/validate-data.ts`)

El script debe terminar con código de salida `1` y mensaje legible si falla cualquiera de estas comprobaciones:

1. `elements.mock.json` y `levels.mock.json` cumplen sus respectivos esquemas Zod.
2. No hay `id` duplicados en `elements` ni en `levels`, y `boardPalette` no contiene duplicados.
3. Todo ID en `boardPalette`, `referenceSolutionIds` y `guidedSlotIds` (si existe) existe en `elements`.
4. `coreBase` y `target` están dentro de `emissionBounds`.
5. `referenceSolutionIds.length <= coreSlots`, todos sus IDs están en `boardPalette`, y no hay duplicados si `allowDuplicateEquipped === false`.
6. Ejecutar `computeEmission(coreBase, referenceSolutionElements, level.emissionStrategy)` produce `matched === true` contra `target`.
7. `coreBase` por sí solo **no** resuelve ya el objetivo (`matched === false` con `[]`), evitando niveles triviales por error.

## 5. Plantilla simplificada para traducir datos del profesor a JSON

Cuando el profesor devuelva su lista de componentes reales, basta mapear cada fila a esta tabla (una hoja de cálculo sencilla) para reemplazar `elements.mock.json` sin tocar código:

| Nombre visible | Código corto (1–3) | Categoría                               | Desplazamiento color (nm) | Cambio intensidad (%)     | Explicación breve (1 línea) |
|----------------|--------------------|-----------------------------------------|---------------------------|---------------------------|-----------------------------|
| *(Rellenar)*   | *(Rellenar)*       | `dopant / surface / defect / molecular` | *(ej.* `+40` *o* `-20`*)* | *(ej.* `+25` *o* `-15`*)* | *(Rellenar)*                |
