# Requirements Document — Calc-3D: Multivariable Calculus & Vector Field Explorer

## Introduction

Calc-3D is the first of two applications built on `@lab/core`. It helps
100L/200L engineering students *see* the three ideas they most often learn
only as symbols: **partial derivatives and tangent planes**, **divergence and
flux (the divergence theorem)**, and **volume by the disc method as a limit
of Riemann sums**.

The app contains only domain code: three lab folders (manifest, compute,
scene, property tests) plus a thin entry point that calls `createLabApp`.
Everything else — controls, formulas, 3D shell, URL sharing — comes from the
skeleton. This is the evidence for the Skeleton Crew category.

## Glossary
- **Math coordinates** — right-handed (x, y, z) with z up, as in textbooks.
- **Scene coordinates** — Three.js (X, Y, Z) with Y up.
- **Surface** — the graph z = f(x, y) of Lab 1.
- **Field** — the vector field **F**(x, y, z) of Lab 2.
- **Probe cube** — the axis-aligned cube Lab 2 measures flux through.

## Requirements

### Requirement 1 — App built only from the skeleton

**User Story:** As a judge or lab author, I want Calc-3D to contain only
domain code, so that it proves the skeleton is reusable.

#### Acceptance Criteria
1. THE app SHALL be created with a single `createLabApp({ title, labs })` call
   in `apps/calc-3d/src/main.tsx`.
2. THE app SHALL import only from `@lab/core`, `@lab/core/testing`,
   React/Three/drei, and its own folders — never from `apps/mech-dynamics`.
3. EACH lab SHALL live in `apps/calc-3d/src/labs/<lab-id>/` with exactly
   `manifest.json`, `compute.ts`, `Scene.tsx`, `compute.pbt.test.ts`, `index.ts`.
4. THE app SHALL register its labs in the order: `tangent-plane`,
   `flux-cube`, `disc-method`, and open `tangent-plane` by default.

### Requirement 2 — Lab 1: Surface, partial derivatives and tangent plane

**User Story:** As a student, I want to move a point on a 3D surface and watch
the tangent plane and gradient respond, so that I understand what ∂z/∂x,
∂z/∂y and the gradient mean geometrically.

#### Acceptance Criteria
1. THE lab SHALL plot z = A·sin(a·x)·cos(b·y) over x, y ∈ [−3, 3] with
   parameters A, a, b, x₀, y₀ and direction angle φ.
2. THE lab SHALL mark the point P = (x₀, y₀, f(x₀, y₀)) on the surface.
3. THE lab SHALL draw the tangent plane at P as a translucent square patch
   in the derived (ghost) colour.
4. THE lab SHALL draw the x-slice and y-slice curves through P and their
   tangent lines, so each partial derivative is visible as a slope.
5. THE lab SHALL draw the gradient ∇f as an arrow in the xy-plane below P
   and the unit direction u = (cos φ, sin φ) as a second arrow.
6. THE lab SHALL show live equations for f(x₀, y₀), ∂f/∂x, ∂f/∂y, the
   tangent plane equation, and the directional derivative D_u f = ∇f · u.
7. WHEN φ points along ∇f THE readouts SHALL show D_u f equal to |∇f|.

### Requirement 3 — Lab 2: Vector field, divergence and flux

**User Story:** As a student, I want to see a vector field flowing through a
cube and compare flux through its faces with the divergence inside, so that
the divergence theorem stops being abstract.

#### Acceptance Criteria
1. THE lab SHALL use the field
   **F** = (a·x + k·x², b·y − ω·z, c·z + ω·y) with parameters a, b, c, k, ω,
   cube centre (cₓ, c_y, c_z) and side s.
2. THE lab SHALL render the field as a 9 × 9 × 9 grid of arrows over
   [−3, 3]³, scaled and coloured by magnitude, using instancing.
3. THE lab SHALL render the probe cube with each face tinted by the sign and
   size of its flux (outward = ember, inward = violet).
4. THE lab SHALL compute the flux through each of the six faces and the total
   surface flux by numerical integration.
5. THE lab SHALL compute the volume integral of div **F** over the cube
   analytically and show it beside the surface flux, with their difference.
6. THE lab SHALL show live equations for div **F**, curl **F**, the surface
   flux and the volume integral.
7. WHEN only ω changes THE total flux SHALL remain unchanged, and the
   readouts SHALL make that visible (rotation adds curl, not flux).

### Requirement 4 — Lab 3: Solid of revolution by the disc method

**User Story:** As a student, I want to watch discs approximate a solid of
revolution as I add more of them, so that I see an integral as the limit of
a Riemann sum.

#### Acceptance Criteria
1. THE lab SHALL use y = xᵖ on [0, L], revolved about the x-axis, with
   parameters p, L, disc count n and sweep angle θ.
2. THE lab SHALL render the solid as a lathe surface swept through θ
   (0°–360°) so the revolution itself can be animated by the slider.
3. THE lab SHALL render n midpoint discs (instanced) inside the solid.
4. THE lab SHALL compute the exact volume π·L^(2p+1)/(2p+1) and the
   midpoint disc sum, and show both with absolute and percentage error.
5. WHEN n increases THE displayed error SHALL shrink, and the equations SHALL
   show the Riemann sum and the integral side by side.

### Requirement 5 — Mathematical correctness

**User Story:** As an educator, I want the numbers to be trustworthy across
every slider position, so that I can teach from the app.

#### Acceptance Criteria
1. EVERY compute function SHALL be total over its manifest ranges: never
   throw, and return every declared derived key (checked with
   `assertComputeIsTotal`).
2. THE partial derivatives in Lab 1 SHALL agree with central finite
   differences to within 1 × 10⁻⁶ for all valid inputs.
3. THE tangent plane in Lab 1 SHALL pass through P for all valid inputs.
4. THE directional derivative in Lab 1 SHALL never exceed |∇f| (+1 × 10⁻¹²).
5. THE surface flux in Lab 2 SHALL equal the volume integral of div **F** to
   within 1 × 10⁻⁹ relative error for all valid inputs (divergence theorem).
6. THE total flux in Lab 2 SHALL be independent of ω.
7. THE disc sum in Lab 3 SHALL never exceed the exact volume (the integrand
   x^(2p) is convex for p ≥ 0.5).
8. DOUBLING the disc count in Lab 3 SHALL never increase the error
   (M_n ≤ M_2n ≤ V for a convex integrand), and for p ≥ 1 the error SHALL
   stay within the midpoint-rule bound π·L·h²·max|g″|/24.

### Requirement 6 — Coordinates and rendering

**User Story:** As a student used to textbook diagrams, I want z to point up,
so that the 3D view matches my notes.

#### Acceptance Criteria
1. ALL compute functions SHALL work in math coordinates (z up).
2. THE scenes SHALL convert math (x, y, z) to scene (x, z, −y) through one
   shared helper `toScene`.
3. THE axis labels SHALL read x, y, z in math convention.
4. IF a derived value is non-finite THEN THE scene SHALL hide the dependent
   object instead of rendering it.
5. EACH scene SHALL meet the r3f-performance steering budgets (surface
   ≤ 128 × 128 segments, ≤ 729 field arrows, ≤ 60 discs).

### Requirement 7 — Deployment

**User Story:** As a judge, I want a live URL that works on desktop and phone.

#### Acceptance Criteria
1. THE app SHALL build with `pnpm --filter calc-3d build` into
   `apps/calc-3d/dist`.
2. THE app SHALL include a `netlify.toml` that builds it from the monorepo
   root and serves it as a single-page app.
3. WHEN opened with a shared URL THE app SHALL restore the lab and its
   parameters (provided by `@lab/core`).
4. THE app SHALL load with no console errors on current Chrome, Firefox,
   Safari and mobile Chrome.
