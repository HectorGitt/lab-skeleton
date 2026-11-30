# 🧪 Lab Skeleton

**A lean skeleton for interactive 3D engineering & math labs.**
One JSON manifest + one pure `compute` function + one React Three Fiber scene = a full lab with
auto-generated sliders, live KaTeX equations and an orbitable 3D view.

Built for **Kiroween 2026 — Skeleton Crew** with [Kiro](https://kiro.dev).

## Two apps, one skeleton

| App | Folder | Labs | Live |
|---|---|---|---|
| Multivariable Calculus & Vector Field Explorer | [`apps/calc-3d`](apps/calc-3d) | Tangent plane · Vector field & flux · Solid of revolution | _coming soon_ |
| Mechanical Linkages & Dynamics Lab | [`apps/mech-dynamics`](apps/mech-dynamics) | 4-bar linkage · Banked curve · Slider-crank | _coming soon_ |

The skeleton itself lives in [`packages/lab-core`](packages/lab-core).

## Quick start

```bash
pnpm install
pnpm --filter calc-3d dev
pnpm --filter mech-dynamics dev
pnpm -r test --run      # unit + property-based tests
```

## Build your own lab in 5 minutes

_Filled in when `@lab/core` is complete — see `.kiro/specs/01-lab-core-skeleton`._

## Manifest reference

_Kept in sync with `packages/lab-core/src/schema.ts` by the "Sync schema docs" Kiro hook._

## How Kiro was used

See [`.kiro/`](.kiro): steering docs, specs (requirements → design → tasks) and agent hooks.

## License

[MIT](LICENSE)
