# CLAUDE.md — Carbon Dots Match-3 (MVP 0)

Prototipo web educativo (una sola pantalla) sobre la emisión luminosa en *carbon dots*: tablero Match-3 abajo para desbloquear ingredientes y cargar energía UV, bandeja de desbloqueados en el centro y núcleo de carbono arriba con huecos configurables, objetivo de color/intensidad y botón **«Excitar UV»**.

## Stack y comandos

- **Stack:** React + TypeScript (`strict: true`) + Vite + Tailwind CSS + Vitest + Zod.
- **Idioma:** UI y explicaciones al usuario en **español**. Nombres de archivos, tipos, funciones y tests en **inglés**.
- **Comandos:**
  - `npm run dev` — servidor de desarrollo.
  - `npm run typecheck` — `tsc --noEmit` (añadir en Tarea 1).
  - `npm test` — `vitest run`.
  - `npm run validate:data` — valida `data/*.json` contra `src/schemas/` y la resolvibilidad de niveles (añadir en Tarea 1).
  - `npm run build` — build de producción con Vite.

## Mapa del repositorio

```text
CLAUDE.md                      # Este archivo: contexto y reglas globales
.claude/skills/                # Flujos reutilizables (implement-task, verify-core, validate-data)
specs/
  01-architecture.md           # Fronteras, tipos de capa e invariantes OBLIGATORIOS
  02-mvp-spec.md               # Requisitos funcionales y criterios Dado/Cuando/Entonces
  03-data-contract.md          # Esquema de elementos/niveles y fórmula de emisión MVP
  04-tasks.md                  # Checklist atómico por fases (ejecutar de 1 en 1)
data/
  elements.mock.json           # Única fuente de verdad de los ingredientes (datos ficticios)
  levels.mock.json             # Niveles del MVP validados por Zod
src/
  domain/
    match3/                    # Motor puro de tablero: swap, matches, gravedad, relleno, deadlock
    emission/                  # Cálculo puro de color/intensidad y evaluación contra objetivo
    game/                      # Estado global puro y transiciones (UV, bandeja, huecos, movimientos)
  schemas/                     # Esquemas Zod compartidos por runtime, tests y scripts
  ui/                          # React + Tailwind + SVG: capa fina de renderizado y animación
scripts/                       # Script CLI de validación de data/*.json
```

## Flujo de trabajo obligatorio (SDD)

1. Antes de editar código, lee `specs/01-architecture.md` y **solo** la tarea activa en `specs/04-tasks.md` (más las secciones de `02-mvp-spec.md` / `03-data-contract.md` que referencie).
2. Implementa primero lógica pura + tests unitarios en `src/domain/`; toca `src/ui/` únicamente cuando los tests del dominio estén en verde.
3. No marques una tarea como hecha ni des por válida la sesión sin pasar:  
   `npm run typecheck && npm test && npm run validate:data && npm run build`.
4. Cambios estrictamente acotados a la tarea actual: **no refactorices** código no relacionado ni añadas dependencias sin pedirlo.
5. Si detectas ambigüedad o conflicto entre specs y código, **detente y pregunta** antes de improvisar reglas.

## Guardarraíles de alcance (PROHIBIDO en MVP 0)

- **NO** implementar caramelos especiales, bombas, fichas rayadas ni combos 4/5.
- **NO** añadir temporizadores, modo arcade/contrarreloj, menú principal, selector de niveles, sistema de estrellas persistente, sonido, backend, autenticación ni analítica.
- **NO** añadir eventos de pH, fluoróforos, purificación, defectos disipadores avanzados ni acoplamiento de dos núcleos.
- **NO** instalar motores gráficos o físicas (`phaser`, `matter-js`, `three`, `unity`, etc.). Usa SVG/CSS y animaciones ligeras.
- **NO** hardcodear nombres químicos reales (`-OH`, `B`, `N`, `S`, `-COOH`, `-NH2`, etc.) ni efectos numéricos dentro de `src/`. Todo sale de `data/*.json`.
- **NO** usar `any`, `@ts-ignore`, `dangerouslySetInnerHTML` ni silenciamiento de errores (`catch {}` vacíos).
- La UI debe mostrar siempre el aviso visible: `MODO DEMO — Datos químicos ficticios`.

## Referencias

- Fronteras, PRNG con semilla e invariantes Match-3: `specs/01-architecture.md`.
- Comportamiento, estados de error y casos borde: `specs/02-mvp-spec.md`.
- Contrato de datos JSON y cálculo de emisión: `specs/03-data-contract.md`.
- Plan de implementación secuencial: `specs/04-tasks.md`.