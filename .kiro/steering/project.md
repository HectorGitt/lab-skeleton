---
inclusion: always
---

# Lab Skeleton — Project Context

## What this is
Lab Skeleton is a lean, open-source template for building interactive 3D
engineering and math labs. One **JSON lab manifest** (parameters, equations,
camera) + one **compute function** + one **R3F scene component** = a complete
lab with sliders, live KaTeX formulas, and an orbitable 3D view.

Two distinct applications are built on the same skeleton to prove versatility:

| Folder | App | Presets |
|---|---|---|
| `apps/calc-3d` | Multivariable Calculus & Vector Field Explorer | Surface + tangent plane, vector field + flux, solid of revolution |
| `apps/mech-dynamics` | Mechanical Linkages & Dynamics Lab | 4-bar linkage, banked curve / inclined plane, slider-crank |

## Who it is for
First- and second-year engineering students (100L/200L) who need to *see*
partial derivatives, flux, linkage kinematics and force balances — and the
educators who want to build new labs in minutes, not weeks.

## Repository layout
```
.kiro/                 steering, specs, hooks (NEVER gitignore this)
packages/lab-core/     the skeleton: schema, pure math utils, shared UI
apps/calc-3d/          app #1 — imports only from @lab/core + its own labs
apps/mech-dynamics/    app #2 — imports only from @lab/core + its own labs
```

## Hard boundaries
- `packages/lab-core` must contain **zero domain knowledge** (no calculus, no
  mechanics). If code mentions a specific formula, it belongs in an app.
- Apps must never import from each other. Shared needs go into `lab-core`.
- Every lab lives in `apps/<app>/src/labs/<lab-id>/` with exactly:
  `manifest.json`, `compute.ts`, `Scene.tsx`, `compute.pbt.test.ts`, `index.ts`.
- Pure math (solvers, compute functions) lives in `.ts` files with no React
  import so it can be property-tested in isolation.

## Tooling
- pnpm workspaces, TypeScript strict, Vite, React 18
- @react-three/fiber + @react-three/drei for 3D, KaTeX for formulas
- Zod for manifest validation, Tailwind for styling
- Vitest + fast-check for unit and property-based tests
- Deploy: Netlify, one site per app

## Definition of done for any task
1. `pnpm -r typecheck` passes with no errors.
2. `pnpm -r test --run` passes, including property-based tests.
3. No new `any`, no `@ts-ignore`, no console errors in the browser.
4. The task checkbox in the relevant `tasks.md` is ticked.
