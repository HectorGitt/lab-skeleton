---
inclusion: always
---

# Schema, TypeScript and Math Conventions

## TypeScript
- `strict: true`, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true`.
- No `any`. Use `unknown` and narrow. No `@ts-ignore` / `@ts-expect-error`
  without a comment explaining why and a linked task.
- Prefer `type` aliases for data and `interface` only for extendable contracts.
- Named exports only; no default exports (except where Vite/React tooling
  requires it).
- Public API of `@lab/core` is re-exported from `packages/lab-core/src/index.ts`
  and nothing else is imported by apps.

## Lab manifest (the "single JSON schema")
- A manifest is **pure JSON** — no functions. It is validated at load time by
  the Zod schema in `packages/lab-core/src/schema.ts`.
- `LabManifest` TypeScript types are always `z.infer<typeof LabManifestSchema>`.
  Never hand-write a parallel type.
- IDs are `kebab-case` for labs and `camelCase` for parameters/derived values,
  validated by regex in the schema.
- Every parameter must satisfy: `min < max`, `step > 0`,
  `min ≤ defaultValue ≤ max`. The schema enforces this with `.superRefine`.
- Equations are KaTeX **templates**: `{{name}}` placeholders refer to a
  parameter id or a key returned by the lab's `compute` function.
  Optional format suffix: `{{name:2}}` = 2 decimal places.
- Units are SI by default; display units (deg) are converted in `compute`,
  never inside a scene.

## Math / physics code
- All solvers and `compute` functions are **pure, synchronous, and
  side-effect free**. No React, no Three.js imports in these files.
- They must **never throw** for any input inside the declared parameter
  ranges. Out-of-domain results return `NaN` and set a `valid: false` flag
  (e.g. a non-Grashof linkage position that cannot close).
- Angles are radians internally. Name variables with units when ambiguous
  (`thetaRad`, `speedMs`).
- Use `Math.hypot`, `Math.atan2` and clamp inputs to `Math.acos`/`Math.asin`
  to `[-1, 1]` to avoid floating-point NaNs.

## Testing
- Every pure function exported from `lab-core` or a lab's `compute.ts` gets a
  **property-based test** with fast-check (`*.pbt.test.ts`) in addition to
  any example tests.
- Properties should state invariants, not re-implement the function:
  ranges, idempotence, round-trips, conservation laws, symmetry, finiteness.
- Generators must draw from the manifest's declared parameter ranges
  (use the `arbitraryParams(manifest)` helper from `@lab/core/testing`).
- Use `fc.assert(..., { numRuns: 200 })` by default; keep each suite < 2 s.
- When a property fails, add the shrunk counterexample as a named example
  test so it stays covered.
