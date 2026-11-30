---
inclusion: manual
description: "Manually triggered: creates a new lab preset folder (manifest, compute, Scene, property test, index) inside an app, wired into its lab list."
---

Scaffold a new lab. Ask me for: the target app (calc-3d or mech-dynamics), the lab id (kebab-case), a one-line description, and its parameters (name, symbol, range, step, default, unit). Then create apps/<app>/src/labs/<lab-id>/ with manifest.json, compute.ts (pure, never throws), Scene.tsx (follows r3f-performance steering), compute.pbt.test.ts (uses assertComputeIsTotal plus at least one physical/mathematical invariant), and index.ts exporting defineLab(...). Register it in the app's labs list, then run typecheck and tests.
