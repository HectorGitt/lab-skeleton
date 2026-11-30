# Implementation Plan — Lab Core Skeleton

- [ ] 1. Scaffold the pnpm monorepo
  - Create root `package.json` (private, scripts: `dev`, `build`, `test`,
    `typecheck`, `lint` delegating with `pnpm -r`), `pnpm-workspace.yaml`
    (`packages/*`, `apps/*`), shared `tsconfig.base.json` with the strict
    flags from the schema-conventions steering.
  - Create `packages/lab-core` with `package.json` (`@lab/core`, exports
    `.` and `./testing`), `tsconfig.json`, `vitest.config.ts`.
  - Install: react, react-dom, three, @react-three/fiber, @react-three/drei,
    katex, zod, zustand; dev: typescript, vitest, fast-check,
    @testing-library/react, jsdom, @types/three, @types/katex.
  - Verify `pnpm -r typecheck` and `pnpm -r test --run` succeed on an empty
    test.
  - _Requirements: 8.3_

- [ ] 2. Manifest schema and validation
  - [ ] 2.1 Implement `ParameterDefSchema`, `EquationDefSchema`,
    `ReadoutDefSchema`, `LabManifestSchema` and inferred types in `schema.ts`.
    - _Requirements: 1.1, 1.6_
  - [ ] 2.2 Implement `extractPlaceholders` in `template.ts` (needed by
    validation) and `validateManifestInvariants` (ranges, unique ids,
    placeholder resolution, readout keys).
    - _Requirements: 1.3, 1.4, 1.5_
  - [ ] 2.3 Implement `parseManifest` returning path-prefixed error strings.
    - _Requirements: 1.2_
  - [ ] 2.4 Write a fast-check arbitrary for valid manifests and property
    tests P1–P4 in `tests/schema.pbt.test.ts`.
    - _Requirements: 1.2, 1.3, 1.4, 1.5_

- [ ] 3. Parameter maths
  - [ ] 3.1 Implement `defaultParams`, `normalizeParam`, `normalizeAll` in
    `params.ts`, including step-precision rounding.
    - _Requirements: 2.1, 2.2, 2.4_
  - [ ] 3.2 Property tests P5–P7 in `tests/params.pbt.test.ts`; add any
    shrunk counterexamples as example tests.
    - _Requirements: 2.2, 2.3, 2.4_

- [ ] 4. Templates and number formatting
  - [ ] 4.1 Implement `formatNumber` and `renderTemplate` in `template.ts`.
    - _Requirements: 4.1, 4.2, 4.3_
  - [ ] 4.2 Property tests P10–P11 in `tests/template.pbt.test.ts`.
    - _Requirements: 4.2, 4.3_

- [ ] 5. URL state
  - [ ] 5.1 Implement `encodeLabState` / `decodeLabState` in `url.ts`.
    - _Requirements: 3.1, 3.2_
  - [ ] 5.2 Implement `arbitraryParams(manifest)` and
    `assertComputeIsTotal(lab)` in `src/testing/index.ts`.
    - _Requirements: 8.1, 8.2_
  - [ ] 5.3 Property tests P8, P9, P12 in `tests/url.pbt.test.ts`.
    - _Requirements: 3.2, 3.3, 8.1_

- [ ] 6. Checkpoint — all pure logic green
  - Run `pnpm -r typecheck` and `pnpm -r test --run`; fix any failures
    before touching UI.

- [ ] 7. Lab definition and store
  - [ ] 7.1 Implement `defineLab` and `LabModule`/`SceneProps` types.
    - _Requirements: 5.1_
  - [ ] 7.2 Implement the zustand store with per-lab params, `setParam`
    (always normalised), `reset`, `selectLab`, and the 250 ms throttled URL
    sync.
    - _Requirements: 3.1, 3.4, 5.3, 7.3_

- [ ] 8. Theme
  - Create `theme/tokens.ts` and `theme/tailwind-preset.cjs` with the
    Midnight Laboratory palette and fonts from the ui-aesthetic steering.
  - _Requirements: 6.1_

- [ ] 9. Shared UI components
  - [ ] 9.1 `LabShell`: Canvas, PerformanceMonitor, OrbitControls, Grid,
    axes, lights, fog, CameraRig, reduced-motion handling, aria-label.
    - _Requirements: 6.1, 6.2, 6.3, 6.4_
  - [ ] 9.2 `ParameterPanel`: slider + number input per parameter, KaTeX
    symbol, unit, keyboard stepping, Reset button.
    - _Requirements: 7.1, 7.2, 7.3_
  - [ ] 9.3 `Readouts` and `FormulaBar` (KaTeX non-throwing, ember/ghost
    macros).
    - _Requirements: 4.4, 7.4_
  - [ ] 9.4 `PresetSwitcher` and `LabErrorBoundary`.
    - _Requirements: 5.3, 5.4_
  - [ ] 9.5 Component tests: ParameterPanel keyboard stepping and reset;
    FormulaBar survives malformed LaTeX.
    - _Requirements: 4.4, 7.2, 7.3_

- [ ] 10. App factory and responsive layout
  - Implement `createLabApp` composing all components with desktop dock and
    < 768 px stacked layout; compute wrapped in try/catch with error state.
  - _Requirements: 5.2, 5.3, 5.4, 7.5_

- [ ] 11. Example lab and public API
  - Add `example/` with a "spinning cube" lab (size, speed params; volume
    derived; one equation) using only the public API, plus a Vite dev
    entry to view it.
  - Finalise `src/index.ts` exports; confirm apps can import nothing else.
  - _Requirements: 5.1, 5.2_

- [ ] 12. Final checkpoint
  - `pnpm -r typecheck`, `pnpm -r test --run`, run the example lab in the
    browser with no console errors, then update README "Build your own lab
    in 5 minutes" section.
