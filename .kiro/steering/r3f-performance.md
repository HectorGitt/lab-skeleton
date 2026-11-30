---
inclusion: fileMatch
fileMatchPattern: "**/*.tsx"
---

# React Three Fiber Performance Rules

Target: a steady **60 fps on a mid-range laptop** and usable on a phone.
These rules are non-negotiable in any `.tsx` file that renders inside `<Canvas>`.

## Rendering loop
- **Never call `setState` inside `useFrame`.** Mutate refs instead
  (`meshRef.current.rotation.y += delta`).
- `useFrame` callbacks must be allocation-free: no `new THREE.Vector3()`,
  no array spreads, no object literals per frame. Hoist scratch objects to
  module scope or `useMemo`.
- Animation must scale by `delta`, never assume a fixed frame time.
- Prefer `frameloop="demand"` on the Canvas for static labs and call
  `invalidate()` when parameters change; use `"always"` only for labs with
  continuous motion (linkages, slider-crank).

## Geometry and materials
- Build geometry in `useMemo` keyed on the exact parameters it depends on.
  Never rebuild geometry on every render.
- When a memoised geometry is replaced, the previous one must be disposed
  (`useEffect(() => () => geometry.dispose(), [geometry])`).
- For many identical objects (vector-field arrows, Riemann boxes) use
  `<instancedMesh>` and update `instanceMatrix` — never map to hundreds of
  `<mesh>` elements.
- Cap resolution: surfaces ≤ 128×128 segments, vector fields ≤ 12³ arrows,
  Riemann sums ≤ 400 instances. Expose resolution as a parameter if needed.
- Share materials across meshes; do not create a material per instance.

## Parameter flow
- Slider values flow: `ParameterPanel` → store → `compute(params)` (pure) →
  `Scene` props. Scenes never compute physics/maths inline; they read the
  `derived` object returned by `compute`.
- Wrap `compute` results in `useMemo` keyed on the params object.

## Cleanup and safety
- Every `useEffect` that subscribes, creates textures, or starts timers must
  return a cleanup.
- Guard non-finite values before they reach Three.js: if a derived value is
  `NaN`/`Infinity`, hide the affected object instead of passing it to a
  position/scale (a single NaN can blank the whole scene).
- Use `<Html>` from drei sparingly (max ~6 labels per scene); it is DOM and
  expensive.

## Device fallback
- Use `dpr={[1, 2]}` on the Canvas.
- Use drei `<PerformanceMonitor>` in `LabShell` to drop DPR on slow devices.
