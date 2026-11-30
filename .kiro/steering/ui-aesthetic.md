---
inclusion: fileMatch
fileMatchPattern: "**/*.{tsx,css}"
---

# UI Aesthetic — "Midnight Laboratory"

The labs look like a blueprint lit by a lamp in a dark lab at midnight:
precise, calm, quietly spooky (it is Kiroween). Function first — every
visual choice must help the learner read the maths or the mechanism.

## Palette (Tailwind theme tokens — never hard-code hex in components)
| Token | Hex | Use |
|---|---|---|
| `lab-void` | `#0b0d12` | page / canvas background |
| `lab-panel` | `#141821` | side panels, cards |
| `lab-line` | `#252b38` | borders, grid minor lines |
| `lab-ink` | `#e6e8ef` | primary text |
| `lab-muted` | `#8a91a3` | secondary text, units |
| `lab-ember` | `#ff7a1a` | primary accent: active slider, selected preset, key vectors |
| `lab-ghost` | `#7cf5c4` | secondary accent: derived quantities, tangent planes, valid states |
| `lab-blood` | `#ff4d6d` | warnings, invalid / slip / cannot-close states |
| `lab-violet` | `#a78bfa` | tertiary series (third vector, alternate surface) |

Colour meaning is consistent across both apps: **ember = what the user
controls, ghost = what the maths derives, blood = constraint violated.**

## Typography
- UI: `Inter` (fallback system-ui). Numbers: `JetBrains Mono` with
  `font-variant-numeric: tabular-nums` so values don't jitter.
- KaTeX renders in `lab-ink`; substituted live values are wrapped in
  `\textcolor{ember}` / `\textcolor{ghost}` macros defined in `FormulaBar`.

## Layout
- Desktop: 3D canvas fills the viewport; parameter panel docked right
  (320 px); formula bar docked bottom; preset switcher top-left.
- Mobile (< 768 px): canvas top 55 vh, panels stack below, sliders get
  44 px touch targets.
- No horizontal scrolling at any width ≥ 320 px.

## 3D scene defaults (set in `LabShell`)
- Infinite grid in `lab-line`, fading with distance; axes coloured
  X ember, Y ghost, Z violet at 60% opacity.
- Soft ambient + one key light; subtle fog matching `lab-void`.
- A faint volumetric "lamp glow" is allowed in `LabShell` only — scenes
  must not add decorative effects.

## Spooky, but restrained
- Allowed: a subtle flicker on the title on load, cobweb corner glyph on the
  preset switcher, ghost-green glow on derived objects, a "the linkage cannot
  close… 💀" message for invalid states.
- Not allowed: anything that obscures data, moving backgrounds, sound by
  default, or effects that cost > 1 ms per frame.

## Accessibility
- Every slider has a visible label, a `<label for>`, keyboard arrows step by
  `step`, Shift+arrow by `10 × step`.
- Text contrast ≥ 4.5:1 against `lab-panel`.
- Respect `prefers-reduced-motion`: disable flicker and auto-rotation.
- Each lab provides a one-sentence `description` that is exposed as the
  canvas `aria-label`.
