# Implementation Plan — Calc-3D

> Depends on `01-lab-core-skeleton` tasks 1–11 being complete.

- [ ] 1. Promote arrow primitives into the skeleton
  - [ ] 1.1 Implement `Arrow` and `InstancedArrows` in
    `packages/lab-core/src/primitives/`, export from `@lab/core`; skip
    zero-length and non-finite vectors; follow r3f-performance steering
    (no per-frame allocation, shared materials, geometry disposal).
    - _Requirements: 6.4, 6.5_
  - [ ] 1.2 Add both arrows to the lab-core example lab to verify them
    visually.
    - _Requirements: 6.4_

- [ ] 2. Scaffold the app
  - Create `apps/calc-3d` (Vite React TS): `package.json` with
    `"@lab/core": "workspace:*"`, `vite.config.ts`, Tailwind config using
    the lab-core preset, `index.html`, `src/main.tsx` calling
    `createLabApp({ title: "Calc-3D · Phantom Gradients", tagline, labs })`
    with an empty-safe `labs/index.ts`.
  - Add `typecheck`, `test`, `build`, `dev` scripts; confirm
    `pnpm --filter calc-3d typecheck` passes.
  - _Requirements: 1.1, 1.2, 7.1_

- [ ] 3. Coordinate helpers
  - [ ] 3.1 Implement `scene/coords.ts` (`toScene`, `toSceneVec`) and
    `scene/colors.ts` (magnitude → theme colour ramp).
    - _Requirements: 6.1, 6.2_
  - [ ] 3.2 Property test C2 in `scene/coords.pbt.test.ts`.
    - _Requirements: 6.2_
  - [ ] 3.3 Implement `scene/SurfaceMesh.tsx` (memoised geometry, vertex
    colours by height, disposal on change).
    - _Requirements: 2.1, 6.5_

- [ ] 4. Lab 1 — tangent-plane
  - [ ] 4.1 Write `manifest.json` exactly as in the design table and
    equations; confirm `defineLab` accepts it.
    - _Requirements: 2.1, 2.6_
  - [ ] 4.2 Implement `compute.ts` (`compute`, `surfaceHeight`,
    `tangentPlaneZ`).
    - _Requirements: 2.2, 2.5, 2.7_
  - [ ] 4.3 Property tests C1, C3–C6 plus the example test
    "∇f = 0 at (π/2, 0) for A = a = b = 1".
    - _Requirements: 5.1, 5.2, 5.3, 5.4_
  - [ ] 4.4 Implement `Scene.tsx`: surface, point P, tangent patch, slice
    curves with tangent segments, gradient and direction arrows.
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 6.3_

- [ ] 5. Checkpoint — Lab 1 end to end
  - Run typecheck and tests; open the app, drag x₀, y₀ and φ, confirm the
    tangent plane tracks P and D_u f hits |∇f| when φ aligns with ∇f.

- [ ] 6. Lab 2 — flux-cube
  - [ ] 6.1 Write `manifest.json` from the design.
    - _Requirements: 3.1, 3.6_
  - [ ] 6.2 Implement `compute.ts`: `field`, 3 × 3 Gauss–Legendre face
    integrals, analytic volume integral, divergence at centre, curl.
    - _Requirements: 3.4, 3.5, 3.6_
  - [ ] 6.3 Property tests C1, C7–C10 plus the example test
    "F = (x, y, z) through the unit cube gives flux 3".
    - _Requirements: 5.1, 5.5, 5.6_
  - [ ] 6.4 Implement `Scene.tsx`: 9³ instanced field arrows, flux-tinted
    cube faces, per-face normal arrows.
    - _Requirements: 3.2, 3.3, 3.7, 6.5_

- [ ] 7. Lab 3 — disc-method
  - [ ] 7.1 Write `manifest.json` from the design.
    - _Requirements: 4.1, 4.5_
  - [ ] 7.2 Implement `compute.ts` (`compute`, `discRadii`).
    - _Requirements: 4.4_
  - [ ] 7.3 Property tests C1, C11–C14 plus the example test
    "cone y = x on [0, 1] has volume π/3".
    - _Requirements: 5.1, 5.7, 5.8_
  - [ ] 7.4 Implement `Scene.tsx`: lathe surface swept by θ, generating
    curve, instanced discs.
    - _Requirements: 4.2, 4.3, 6.5_

- [ ] 8. Register labs and polish
  - Register labs in order (`tangent-plane`, `flux-cube`, `disc-method`),
    tune each camera position, check axis labels read x, y, z in math
    convention, verify every scene at 375 px width and desktop.
  - _Requirements: 1.3, 1.4, 6.3_

- [ ] 9. Deploy
  - Add `apps/calc-3d/netlify.toml`, run `pnpm --filter calc-3d... build`
    locally, create the Netlify site, deploy, and add the live URL to the
    root README table.
  - _Requirements: 7.1, 7.2, 7.3_

- [ ] 10. Final checkpoint
  - `pnpm -r typecheck` and `pnpm -r test --run` green; live site loads
    with no console errors on desktop and phone; a shared URL restores the
    lab and its parameters.
  - _Requirements: 7.3, 7.4_
