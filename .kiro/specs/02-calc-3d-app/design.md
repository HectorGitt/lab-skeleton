# Design Document — Calc-3D

## Overview

Calc-3D is a Vite + React app that hands three `LabModule`s to
`createLabApp`. Each lab is a self-contained folder; the only shared app
code is a small set of scene helpers. The pure maths in each `compute.ts`
is the heart of the app and is property-tested against calculus theorems,
not against itself.

```
apps/calc-3d/
├── index.html
├── netlify.toml
├── package.json            name "calc-3d", deps: "@lab/core": "workspace:*"
├── tailwind.config.cjs     presets: [require('@lab/core/tailwind-preset')]
├── vite.config.ts
└── src/
    ├── main.tsx            createLabApp({ title, tagline, labs }) → render
    ├── labs/
    │   ├── index.ts        export const labs = [tangentPlane, fluxCube, discMethod]
    │   ├── tangent-plane/  manifest.json · compute.ts · Scene.tsx · compute.pbt.test.ts · index.ts
    │   ├── flux-cube/      …
    │   └── disc-method/    …
    └── scene/
        ├── coords.ts       toScene, toSceneVec (pure, tested)
        ├── SurfaceMesh.tsx parametric z = f(x, y) mesh with height colouring
        └── colors.ts       magnitude → colour ramp using theme tokens
```

### Generic primitives promoted to the skeleton
Arrows are needed by both apps (gradients and fields here, forces in
mech-dynamics). They carry no domain knowledge, so they go into
`@lab/core` instead of being duplicated:

- `packages/lab-core/src/primitives/Arrow.tsx` — one arrow from `origin` along
  `vector`, with colour, shaft radius and head proportions; hides itself if
  any component is non-finite or the length is ~0.
- `packages/lab-core/src/primitives/InstancedArrows.tsx` — N arrows in one
  `instancedMesh` (shaft + head), driven by `Float32Array`s of origins and
  vectors, with per-instance colour.
- Both exported from `@lab/core` as `Arrow`, `InstancedArrows`.

App title: **"Calc-3D · Phantom Gradients"**, tagline: *"Multivariable
calculus you can orbit."*

## Coordinates (`scene/coords.ts`)

```ts
// math (x, y, z) with z up  →  three.js (X, Y, Z) with Y up
export const toScene = (x: number, y: number, z: number): [number, number, number] => [x, z, -y];
```
All `compute.ts` files use math coordinates only. Scenes call `toScene`
for every position/vector. Property: `toScene` preserves length and is a
proper rotation (determinant +1), so cross products and right-hand rules
stay correct.

## Lab 1 — `tangent-plane`

### Manifest
| id | symbol | min | max | step | default | unit |
|---|---|---|---|---|---|---|
| `amp` | `A` | 0.2 | 2 | 0.1 | 1 | |
| `a` | `a` | 0.2 | 3 | 0.1 | 1 | |
| `b` | `b` | 0.2 | 3 | 0.1 | 1 | |
| `x0` | `x_0` | −3 | 3 | 0.05 | 0.8 | |
| `y0` | `y_0` | −3 | 3 | 0.05 | 0.4 | |
| `phiDeg` | `\varphi` | 0 | 360 | 1 | 30 | deg |

`derivedKeys`: `z0, fx, fy, gradMag, gradAngleDeg, dirDeriv, ux, uy`.
Camera `[6, 5, 6]`, `animated: false`.

Equations:
- `f(x,y) = {{amp}}\sin({{a}}x)\cos({{b}}y)`
- `f(x_0,y_0) = \ghost{ {{z0:3}} }`
- `\frac{\partial f}{\partial x} = A a\cos(a x_0)\cos(b y_0) = \ghost{ {{fx:3}} }`
- `\frac{\partial f}{\partial y} = -A b\sin(a x_0)\sin(b y_0) = \ghost{ {{fy:3}} }`
- `z = {{z0:2}} + {{fx:2}}(x-{{x0}}) + {{fy:2}}(y-{{y0}})`
- `D_{\mathbf u}f = \nabla f\cdot\mathbf u = \ghost{ {{dirDeriv:3}} } \le |\nabla f| = {{gradMag:3}}`

Readouts: `gradMag`, `gradAngleDeg` (deg), `dirDeriv`.

### Compute
```ts
f(x, y)  = A sin(a x) cos(b y)
fx       = A a cos(a x0) cos(b y0)
fy       = −A b sin(a x0) sin(b y0)
gradMag  = hypot(fx, fy)
gradAngleDeg = atan2(fy, fx) in degrees, normalised to [0, 360)
u        = (cos φ, sin φ),   dirDeriv = fx·ux + fy·uy
```
Also exports `surfaceHeight(params, x, y)` and `tangentPlaneZ(params, x, y)`
for the scene and tests.

### Scene
- `SurfaceMesh` 96 × 96 segments over [−3, 3]², vertex colours by height,
  rebuilt only when `amp, a, b` change (memo key).
- Point P: small glowing sphere (ember).
- Tangent plane: 2 × 2 patch centred on P, ghost colour, 35% opacity,
  `depthWrite={false}`.
- Slice curves: `Line` along y = y₀ and x = x₀ (violet), each with a short
  tangent segment (ghost).
- `Arrow` for ∇f at (x₀, y₀, 0) (ghost) and for **u** (ember); a faint
  vertical dashed line from P down to the xy-plane connects them.

## Lab 2 — `flux-cube`

### Manifest
| id | symbol | min | max | step | default |
|---|---|---|---|---|---|
| `a` | `a` | −2 | 2 | 0.1 | 0.5 |
| `b` | `b` | −2 | 2 | 0.1 | 0.3 |
| `c` | `c` | −2 | 2 | 0.1 | −0.2 |
| `k` | `k` | −1 | 1 | 0.05 | 0.2 |
| `omega` | `\omega` | −2 | 2 | 0.1 | 0.8 |
| `cx` | `c_x` | −2 | 2 | 0.1 | 0.5 |
| `cy` | `c_y` | −2 | 2 | 0.1 | 0 |
| `cz` | `c_z` | −2 | 2 | 0.1 | 0 |
| `side` | `s` | 0.2 | 2.5 | 0.1 | 1.5 |

`derivedKeys`: `fluxXp, fluxXm, fluxYp, fluxYm, fluxZp, fluxZm, fluxSurface,
fluxVolume, fluxDiff, divCenter, curlX`. Camera `[7, 6, 7]`, `animated: true`
(arrow shimmer along the flow, optional).

Equations:
- `\mathbf F = \langle {{a}}x + {{k}}x^2,\; {{b}}y - {{omega}}z,\; {{c}}z + {{omega}}y \rangle`
- `\nabla\cdot\mathbf F = a + b + c + 2kx,\quad \nabla\cdot\mathbf F(\mathbf c) = \ghost{ {{divCenter:3}} }`
- `\nabla\times\mathbf F = \langle 2\omega, 0, 0\rangle = \langle {{curlX:2}}, 0, 0\rangle`
- `\oiint_{\partial V}\mathbf F\cdot d\mathbf S = \ghost{ {{fluxSurface:4}} }`
- `\iiint_V \nabla\cdot\mathbf F\,dV = \ghost{ {{fluxVolume:4}} }`

Readouts: the six face fluxes, `fluxDiff`.

### Compute
With h = s/2 and face centres at c ± h along each axis:
- **Surface flux (numerical):** each face integral uses 3 × 3 Gauss–Legendre
  quadrature over the face (exact for polynomials up to degree 5, so exact
  for this field up to floating point). Outward normals ±x̂, ±ŷ, ±ẑ.
- **Volume integral (analytic):** `fluxVolume = (a + b + c)·s³ + 2k·cx·s³`.
- `divCenter = a + b + c + 2k·cx`, `curlX = 2ω`,
  `fluxDiff = fluxSurface − fluxVolume`.
- Also exports `field(params, x, y, z): [number, number, number]` for the
  scene's arrow grid.

The surface flux is deliberately computed *numerically* from the field and
the volume integral *analytically* from the divergence, so the property test
is a genuine check of the divergence theorem, not an identity.

### Scene
- `InstancedArrows` with 729 instances on a 9³ grid over [−3, 3]³, length
  = clamp(|F| · 0.25, 0.05, 0.6), colour ramp by |F|; arrays rebuilt only
  when field params change.
- Probe cube: 6 face planes; face colour = ember (outward) / violet
  (inward), opacity ∝ |face flux| / max |face flux| (min 0.08); thin
  wireframe edges in ink.
- One `Arrow` per face from its centre along the normal, scaled by face
  flux, so the six numbers have a visible shape.

## Lab 3 — `disc-method`

### Manifest
| id | symbol | min | max | step | default | unit |
|---|---|---|---|---|---|---|
| `p` | `p` | 0.5 | 3 | 0.1 | 1.5 | |
| `L` | `L` | 0.5 | 3 | 0.1 | 2 | |
| `n` | `n` | 1 | 60 | 1 | 8 | |
| `sweepDeg` | `\theta` | 0 | 360 | 5 | 270 | deg |

`derivedKeys`: `dx, volumeExact, volumeDiscs, absError, relErrorPct`.
Camera `[4, 3, 6]`, `animated: false`.

Equations:
- `y = x^{ {{p}} },\quad 0 \le x \le {{L}}`
- `V = \pi\int_0^{L} x^{2p}\,dx = \frac{\pi L^{2p+1}}{2p+1} = \ghost{ {{volumeExact:4}} }`
- `V_n = \sum_{i=1}^{n} \pi\, f(m_i)^2\,\Delta x = \ghost{ {{volumeDiscs:4}} }`
- `|V - V_n| = {{absError:5}}\;({{relErrorPct:2}}\%)`

### Compute
`dx = L/n`, midpoints `m_i = (i − ½)·dx`,
`volumeDiscs = π·Σ m_i^(2p)·dx`, `volumeExact = π·L^(2p+1)/(2p+1)`,
`absError = |volumeExact − volumeDiscs|`,
`relErrorPct = 100·absError/volumeExact`. Also exports `discRadii(params)`
for the scene.

### Scene
- Lathe surface of y = xᵖ (64 profile points) about the x-axis using
  `LatheGeometry` with `phiLength = θ`, rotated so the lathe axis lies along
  math x; ghost colour, 25% opacity, double-sided.
- Generating curve drawn as a bright ember line in the xz-plane.
- `n` discs as one `instancedMesh` of unit cylinders scaled to
  (radius = f(m_i), height = dx·0.96), violet, so the gaps between discs
  stay visible.

## Correctness Properties (fast-check)

All generators come from `arbitraryParams(manifest)`.

| # | Lab | Property | Validates |
|---|---|---|---|
| C1 | all | `assertComputeIsTotal(lab)` | 5.1 |
| C2 | coords | `toScene` preserves vector length and maps x̂×ŷ to the image of ẑ | 6.2 |
| C3 | tangent | `fx`, `fy` equal central differences of `surfaceHeight` (h = 1e−5) within 1e−6 | 5.2 |
| C4 | tangent | `tangentPlaneZ(x0, y0) === z0` (within 1e−12) | 5.3 |
| C5 | tangent | `dirDeriv ≤ gradMag + 1e−12`, and setting φ = `gradAngleDeg` gives `dirDeriv ≈ gradMag` | 5.4, 2.7 |
| C6 | tangent | odd symmetry: `surfaceHeight(−x, y) = −surfaceHeight(x, y)` | sanity |
| C7 | flux | `|fluxSurface − fluxVolume| ≤ 1e−9 · max(1, |fluxVolume|)` | 5.5 |
| C8 | flux | changing only ω leaves `fluxSurface` unchanged (within 1e−9) | 5.6, 3.7 |
| C9 | flux | the six face fluxes sum to `fluxSurface` | 3.4 |
| C10 | flux | with k = 0, scaling side by λ scales flux by λ³ | sanity |
| C11 | disc | `volumeDiscs ≤ volumeExact + 1e−12` | 5.7 |
| C12 | disc | for n ≤ 30: `absError(2n) ≤ absError(n) + 1e−12` | 5.8 |
| C13 | disc | for p ≥ 1: `absError ≤ π·L·dx²·max|g″|/24` with g = x^(2p) | 5.8 |
| C14 | disc | `volumeExact` strictly increases with L | sanity |

Note on C12: for a convex integrand the midpoint rule never overshoots, and
refining each sub-interval replaces g(m) by the mean of g at the two
quarter-points, which is ≥ g(m) by Jensen — so M_n ≤ M_2n ≤ V.

## Error Handling
- All compute functions guard `Math.pow` and divisions; non-finite outputs
  are possible only if a future manifest widens ranges, in which case
  scenes hide the affected object (r3f-performance steering).
- `Arrow`/`InstancedArrows` skip zero-length or non-finite vectors.

## Deployment
`apps/calc-3d/netlify.toml`:
```toml
[build]
  base    = "/"
  command = "pnpm install --frozen-lockfile && pnpm --filter calc-3d... build"
  publish = "apps/calc-3d/dist"

[[redirects]]
  from = "/*"
  to   = "/index.html"
  status = 200
```
Netlify site: base directory left at repo root, config path
`apps/calc-3d/netlify.toml`. Target URL: `calc-3d-lab.netlify.app`
(or nearest available).

## Testing Strategy
- Property tests C1–C14 in each lab's `compute.pbt.test.ts` and
  `scene/coords.pbt.test.ts`.
- Example tests pinning textbook values: f = sin x cos y at (π/2, 0) has
  ∇f = 0; flux of **F** = (x, y, z) through the unit cube is 3; volume of
  y = x on [0, 1] (a cone) is π/3.
- Manual check per lab in the browser at desktop and 375 px widths before
  ticking the final task.
