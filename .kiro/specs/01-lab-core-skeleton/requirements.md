# Requirements Document — Lab Core Skeleton

## Introduction

`@lab/core` is the reusable skeleton behind every Lab Skeleton application.
It turns a pure-JSON **lab manifest**, a pure **compute function**, and an
R3F **scene component** into a complete interactive 3D lab: auto-generated
parameter controls, live KaTeX equations with substituted values, a themed
3D viewport, preset switching, and shareable URLs.

The skeleton must stay lean (no domain knowledge) and flexible enough that
two very different apps — a multivariable-calculus explorer and a mechanical
dynamics lab — are built from it with no duplicated UI code.

## Glossary
- **Lab** — one interactive experience (e.g. "Tangent Plane").
- **Manifest** — the JSON description of a lab (parameters, equations, camera).
- **Compute function** — `(params) => derived`, pure maths for one lab.
- **Derived values** — the record returned by a compute function.
- **Lab app** — a deployable application hosting one or more labs as presets.

## Requirements

### Requirement 1 — Manifest schema and validation

**User Story:** As a lab author, I want to describe a lab in one JSON file
and get clear errors when it is wrong, so that I can build new labs without
reading framework code.

#### Acceptance Criteria
1. THE system SHALL define a Zod schema `LabManifestSchema` containing `id`,
   `title`, `subtitle`, `description`, `parameters`, `equations`, `camera`
   and optional `readouts`.
2. WHEN a manifest is loaded THE system SHALL validate it with
   `LabManifestSchema` and return a typed manifest or a list of
   human-readable errors that include the JSON path.
3. IF a parameter has `min ≥ max`, `step ≤ 0`, or a `defaultValue` outside
   `[min, max]` THEN THE system SHALL reject the manifest.
4. IF two parameters share the same `id` THEN THE system SHALL reject the
   manifest.
5. IF an equation template references a placeholder that is neither a
   parameter id nor a declared `derivedKeys` entry THEN THE system SHALL
   reject the manifest.
6. THE system SHALL derive all manifest TypeScript types via `z.infer`.

### Requirement 2 — Parameter maths

**User Story:** As a learner, I want sliders that always hold sensible
values, so that the simulation never breaks while I explore.

#### Acceptance Criteria
1. THE system SHALL provide `defaultParams(manifest)` returning each
   parameter's `defaultValue`.
2. THE system SHALL provide `normalizeParam(def, value)` that clamps to
   `[min, max]` and snaps to the nearest `min + k·step`, never returning a
   value outside the range.
3. WHEN `normalizeParam` is applied twice THE system SHALL return the same
   value as applying it once (idempotence).
4. IF a non-finite value is passed THEN `normalizeParam` SHALL return the
   parameter's `defaultValue`.

### Requirement 3 — Shareable state

**User Story:** As an educator, I want to share a link that opens a lab with
exact parameter values, so that students see the same configuration I do.

#### Acceptance Criteria
1. THE system SHALL encode the active lab id and parameter values into the
   URL query string.
2. WHEN the app loads with a lab URL THE system SHALL decode it, normalising
   every value, and fall back to defaults for missing or malformed entries.
3. FOR ALL valid parameter records, decoding an encoded record SHALL return
   an equal record (round-trip).
4. WHEN parameters change THE system SHALL update the URL with
   `history.replaceState` at most once every 250 ms.

### Requirement 4 — Live equation templates

**User Story:** As a learner, I want the equations to show the current
numbers, so that I can connect the symbols to what I see in 3D.

#### Acceptance Criteria
1. THE system SHALL provide `renderTemplate(template, values)` that replaces
   each `{{name}}` or `{{name:d}}` placeholder with the formatted value.
2. WHEN a value is non-finite THE system SHALL render `\text{undefined}`
   instead of a number.
3. THE output of `renderTemplate` SHALL never contain the substring `{{`.
4. THE `FormulaBar` component SHALL render each equation with KaTeX in
   non-throwing mode and display KaTeX errors inline instead of crashing.

### Requirement 5 — Lab definition and app factory

**User Story:** As a lab author, I want one function call to create a full
app from my labs, so that each new app is only domain code.

#### Acceptance Criteria
1. THE system SHALL provide `defineLab({ manifest, compute, Scene })` that
   validates the manifest at definition time and returns a typed `LabModule`.
2. THE system SHALL provide `createLabApp({ title, labs, theme? })` returning
   a React component that renders the preset switcher, `LabShell`,
   `ParameterPanel`, and `FormulaBar` for the active lab.
3. WHEN the user selects a different preset THE system SHALL switch the
   active lab, load its default (or URL) parameters, and move the camera to
   the lab's declared position.
4. IF a lab's compute function throws THEN THE system SHALL show an inline
   error panel for that lab and keep the rest of the app usable.

### Requirement 6 — Shared 3D shell

**User Story:** As a lab author, I want lighting, grid, camera controls and
theming to be handled for me, so that my scene only draws the subject.

#### Acceptance Criteria
1. THE `LabShell` SHALL provide an R3F `<Canvas>` with orbit controls, an
   infinite grid, coloured axes, lighting, fog, and adaptive DPR.
2. THE `LabShell` SHALL pass `params` and `derived` to the active `Scene`.
3. WHERE the user prefers reduced motion THE system SHALL disable
   auto-rotation and decorative animation.
4. THE canvas SHALL expose the lab `description` as its `aria-label`.

### Requirement 7 — Auto-generated controls and readouts

**User Story:** As a learner on desktop or phone, I want clear, accessible
controls, so that I can explore with mouse, touch or keyboard.

#### Acceptance Criteria
1. THE `ParameterPanel` SHALL render one labelled slider plus numeric input
   per manifest parameter, showing the KaTeX symbol and unit.
2. WHEN a slider is focused THE arrow keys SHALL step by `step` and
   Shift+arrow by `10 × step`.
3. THE panel SHALL offer a "Reset" control that restores default parameters.
4. WHERE a manifest declares `readouts` THE system SHALL show those derived
   values with label, unit and formatting.
5. WHEN the viewport is narrower than 768 px THE layout SHALL stack the
   panels below the canvas with ≥ 44 px touch targets.

### Requirement 8 — Testing support

**User Story:** As a lab author, I want ready-made property-based testing
helpers, so that every lab's maths is fuzzed across its whole range.

#### Acceptance Criteria
1. THE system SHALL export `arbitraryParams(manifest)` from
   `@lab/core/testing`, a fast-check arbitrary producing valid parameter
   records within each declared range and on-step.
2. THE system SHALL export `assertComputeIsTotal(lab)` that checks, for
   generated params, that `compute` does not throw and that every declared
   `derivedKeys` entry is present.
3. THE core package SHALL include property-based tests for Requirements
   1.3–1.5, 2.2–2.4, 3.3 and 4.2–4.3.
