# Design Document — Lab Core Skeleton

## Overview

`@lab/core` separates every lab into three layers so each can be built and
tested on its own:

```
manifest.json  ──►  LabManifestSchema (Zod)  ──►  typed LabManifest
                                                        │
params (store) ──► normalizeParam ──► compute(params) ──► derived
                                                        │
                    ┌───────────────────────────────────┼───────────────┐
                    ▼                                   ▼               ▼
             ParameterPanel                         Scene (R3F)    FormulaBar
             (sliders, readouts)                    in LabShell    renderTemplate + KaTeX
```

Data flows one way. Only the store holds state; everything else is derived.

## Architecture

### Package layout
```
packages/lab-core/
├── package.json            name "@lab/core", exports "." and "./testing"
├── src/
│   ├── index.ts            public API (only file apps import from)
│   ├── schema.ts           Zod schemas + inferred types
│   ├── params.ts           defaultParams, normalizeParam, normalizeAll
│   ├── url.ts              encodeLabState, decodeLabState
│   ├── template.ts         renderTemplate, extractPlaceholders, formatNumber
│   ├── defineLab.ts        defineLab, LabModule type
│   ├── store.ts            zustand store: activeLabId, params per lab
│   ├── components/
│   │   ├── LabApp.tsx      createLabApp factory + layout
│   │   ├── LabShell.tsx    Canvas, controls, grid, axes, lights
│   │   ├── ParameterPanel.tsx
│   │   ├── FormulaBar.tsx
│   │   ├── Readouts.tsx
│   │   ├── PresetSwitcher.tsx
│   │   └── LabErrorBoundary.tsx
│   ├── theme/
│   │   ├── tokens.ts       palette from ui-aesthetic steering
│   │   └── tailwind-preset.cjs
│   └── testing/
│       ├── index.ts        arbitraryParams, assertComputeIsTotal
└── tests/
    ├── schema.pbt.test.ts
    ├── params.pbt.test.ts
    ├── url.pbt.test.ts
    └── template.pbt.test.ts
```

Apps consume the package through the pnpm workspace (`"@lab/core": "workspace:*"`)
and the shared Tailwind preset.

## Components and Interfaces

### Schema (`schema.ts`)

```ts
const camelId = /^[a-z][a-zA-Z0-9]*$/;
const kebabId = /^[a-z][a-z0-9-]*$/;

export const ParameterDefSchema = z.object({
  id: z.string().regex(camelId),
  label: z.string().min(1),          // "Slope angle"
  symbol: z.string().min(1),         // KaTeX: "\\theta"
  min: z.number().finite(),
  max: z.number().finite(),
  step: z.number().positive(),
  defaultValue: z.number().finite(),
  unit: z.string().optional(),       // "deg", "m/s"
});

export const EquationDefSchema = z.object({
  id: z.string().regex(camelId),
  label: z.string(),
  template: z.string(),              // "\\frac{\\partial z}{\\partial x} = {{dzdx:3}}"
});

export const ReadoutDefSchema = z.object({
  key: z.string().regex(camelId),    // must be a derivedKey
  label: z.string(),
  unit: z.string().optional(),
  decimals: z.number().int().min(0).max(6).default(2),
});

export const LabManifestSchema = z.object({
  id: z.string().regex(kebabId),
  title: z.string().min(1),
  subtitle: z.string(),
  description: z.string().min(1),    // used as canvas aria-label
  parameters: z.array(ParameterDefSchema).min(1),
  derivedKeys: z.array(z.string().regex(camelId)).default([]),
  equations: z.array(EquationDefSchema).default([]),
  readouts: z.array(ReadoutDefSchema).default([]),
  camera: z.object({
    position: z.tuple([z.number(), z.number(), z.number()]),
    target: z.tuple([z.number(), z.number(), z.number()]).default([0, 0, 0]),
    fov: z.number().min(10).max(120).default(50),
  }),
  animated: z.boolean().default(false), // frameloop "always" vs "demand"
}).superRefine(validateManifestInvariants);

export type LabManifest = z.infer<typeof LabManifestSchema>;
export type ParameterDef = z.infer<typeof ParameterDefSchema>;
export type ParamValues = Record<string, number>;

export function parseManifest(json: unknown):
  | { ok: true; manifest: LabManifest }
  | { ok: false; errors: string[] };   // "parameters[2].defaultValue: must be within [0, 90]"
```

`validateManifestInvariants` checks: per-parameter `min < max` and default in
range; unique parameter ids; unique equation ids; no overlap between
parameter ids and `derivedKeys`; every template placeholder and every readout
key resolves to a parameter id or derived key.

### Parameter maths (`params.ts`)

```ts
export function defaultParams(m: LabManifest): ParamValues;
export function normalizeParam(def: ParameterDef, value: number): number;
export function normalizeAll(m: LabManifest, partial: Partial<ParamValues>): ParamValues;
```

`normalizeParam`: non-finite → `defaultValue`; otherwise
`k = round((clamp(v) - min) / step)`, result `min + k·step`, clamped again to
`max` (handles ranges not divisible by step), then rounded to the step's
decimal precision to kill floating-point drift (`0.30000000000000004`).

### URL state (`url.ts`)

```ts
export function encodeLabState(labId: string, params: ParamValues): string; // "lab=tangent-plane&a=1.5&b=2"
export function decodeLabState(search: string, labs: LabManifest[]):
  { labId: string; params: ParamValues };
```

Unknown lab id → first lab. Unknown keys ignored. Values run through
`normalizeAll`. Numbers are serialised with `String(n)` (shortest round-trip
representation).

### Templates (`template.ts`)

```ts
export function extractPlaceholders(template: string): { name: string; decimals?: number }[];
export function formatNumber(v: number, decimals = 2): string;   // "\\text{undefined}" if non-finite; "-0" → "0"
export function renderTemplate(template: string, values: Record<string, number>): string;
```

Placeholder regex: `/\{\{\s*([a-zA-Z][a-zA-Z0-9]*)(?::(\d))?\s*\}\}/g`.
Unknown names render `\text{?}` (manifest validation prevents this in
practice). Any stray `{{` left after replacement is escaped as `\{\{`.

### Lab definition (`defineLab.ts`)

```ts
export type SceneProps = { params: ParamValues; derived: Record<string, number | boolean> };

export type LabModule = {
  manifest: LabManifest;
  compute: (p: ParamValues) => Record<string, number | boolean>;
  Scene: React.ComponentType<SceneProps>;
};

export function defineLab(input: {
  manifest: unknown;                 // imported JSON
  compute: LabModule['compute'];
  Scene: LabModule['Scene'];
}): LabModule;                       // throws at module load with parseManifest errors
```

Throwing at definition time is intentional: a broken manifest fails the
build/test run, not the user's browser.

### App factory (`components/LabApp.tsx`)

```ts
export function createLabApp(opts: {
  title: string;
  tagline?: string;
  labs: LabModule[];
}): React.FC;
```

Layout (desktop): `PresetSwitcher` top-left over the canvas, `LabShell`
full-bleed, `ParameterPanel` + `Readouts` right dock (320 px), `FormulaBar`
bottom dock. Mobile: canvas 55 vh, then panels stacked.

`compute` runs in `useMemo([labId, params])` inside a `try`; an exception
puts the lab into an error state rendered by `LabErrorBoundary` (Req 5.4).
The `Scene` is wrapped in the same boundary.

### Store (`store.ts`)

Zustand store: `{ activeLabId, paramsByLab: Record<labId, ParamValues>,
setParam(id, v), reset(), selectLab(id) }`. `setParam` always calls
`normalizeParam`. A subscriber writes the URL via a 250 ms throttled
`history.replaceState` (Req 3.4). Each lab keeps its own params so switching
presets and back preserves exploration.

### LabShell

R3F `<Canvas dpr={[1,2]} frameloop={animated ? 'always' : 'demand'}>` with
`PerformanceMonitor`, `OrbitControls` (damping, auto-rotate off under
reduced motion), drei `<Grid infiniteGrid>`, axis lines, ambient + key light,
`<fog>`. A `CameraRig` lerps the camera to the lab's declared position when
`activeLabId` changes. Calls `invalidate()` when params change.

### FormulaBar

Renders each equation via `katex.renderToString(renderTemplate(...),
{ throwOnError: false, macros })` with macros `\ember{}` and `\ghost{}` that
map to `\textcolor{#ff7a1a}{}` / `\textcolor{#7cf5c4}{}`.

## Data Models

| Model | Source of truth | Mutability |
|---|---|---|
| `LabManifest` | `manifest.json` per lab | immutable |
| `ParamValues` | zustand store, mirrored to URL | mutated only through `setParam` |
| derived record | `compute(params)` | recomputed, never stored |

## Correctness Properties (fast-check)

| # | Property | Validates |
|---|---|---|
| P1 | For any generated *valid* manifest, `parseManifest` returns `ok: true`. | 1.2 |
| P2 | Mutating a valid manifest so one param has `min ≥ max`, `step ≤ 0`, or out-of-range default always yields `ok: false`. | 1.3 |
| P3 | Duplicating any param id always yields `ok: false`. | 1.4 |
| P4 | A template referencing a random unknown identifier always yields `ok: false`. | 1.5 |
| P5 | For any def and any double (incl. NaN, ±∞), `normalizeParam` result ∈ `[min, max]`. | 2.2, 2.4 |
| P6 | `normalizeParam(d, normalizeParam(d, v)) === normalizeParam(d, v)`. | 2.3 |
| P7 | `(normalizeParam(d, v) - min) / step` is an integer (within 1e-9), unless clamped at `max`. | 2.2 |
| P8 | For any manifest and `arbitraryParams(manifest)` record, `decode(encode(p)) ` deep-equals `p`. | 3.3 |
| P9 | `decode` of arbitrary garbage strings never throws and returns params within ranges. | 3.2 |
| P10 | `renderTemplate` output never contains `{{` for any template string and value map. | 4.3 |
| P11 | For non-finite values, output contains `\text{undefined}` and no `NaN`/`Infinity` text. | 4.2 |
| P12 | `arbitraryParams(m)` only produces values that `normalizeParam` leaves unchanged. | 8.1 |

## Error Handling

- Invalid manifest → `defineLab` throws during module evaluation with all
  Zod errors joined; caught by tests and by the Vite overlay in dev.
- Compute throws → lab-level error panel ("This experiment escaped the lab 💀")
  with the message and a Reset button; other presets still work.
- KaTeX parse error → inline red source text, never a crash.
- Non-finite derived values → scenes hide affected objects (see
  r3f-performance steering); formulas show `\text{undefined}`.

## Testing Strategy

- **Property-based (fast-check):** P1–P12 above, in `tests/*.pbt.test.ts`.
- **Example tests:** one per regression / shrunk counterexample.
- **Component smoke tests:** Vitest + Testing Library for `ParameterPanel`
  (keyboard stepping, reset) and `FormulaBar` (renders, survives bad LaTeX).
  `LabShell` is not unit-tested (WebGL); it is verified in the demo app.
- **Demo lab:** `packages/lab-core/example/` contains a tiny "spinning cube"
  lab used as a living example and for manual checks.
