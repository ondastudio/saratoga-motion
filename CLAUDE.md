# Saratoga Animation System

## Overview
Animated SVG pictograms for the Saratoga project. Each animation is a standalone HTML file with inline CSS keyframes — no external dependencies.

## Reference Template
Use `Insurance Agencies & Brokers/01_File_V2.html` as the canonical style reference for new animations.

## Artboard & Canvas
- HTML canvas: **1440 x 900px**, transparent background, centered flex layout
- SVG viewBox: typically **380-400px** wide, varies by pictogram
- Overflow: hidden

## Color Palette
| Role | Hex | Usage |
|------|-----|-------|
| Primary | `#8740FF` | Main strokes, outlines, nodes |
| Secondary | `#AF63FF` | Accents, connections, arcs, folds |
| Tertiary | `#C694FE` | Highlights, cursors, pulse dots |

No other colors. No fills on shapes unless explicitly required (icons are stroke-only).

## Animation Timeline (Loop Structure)
All animations follow this universal phase structure:

| Phase | Range | Description |
|-------|-------|-------------|
| Reset | 0-5% | Fully invisible |
| Entry | 5-17% | Staggered draw-in |
| Hold | 17-78% | Stable state, secondary effects (glow, pulse, orbit) |
| Exit | 78-95% | Fade out |
| Reset | 95-100% | Invisible again |

## Timing
- **Default loop duration:** 7s (standard), up to 11s for complex paths
- **Timing function:** `ease-in-out` preferred for organic feel; `linear` acceptable for draw-in strokes
- **Stagger between elements:** 70-90ms increments
- **Entry delays:** circles/shapes first (0-0.6s), connections second (0.5-1.2s), effects last (1.0s+)

## Animation Techniques (by priority)
1. **stroke-dashoffset** — primary technique for all draw-in effects. Set `stroke-dasharray` to path length + small overshoot
2. **transform: scale()** — pulse rings, breathing effects, ripple expansions
3. **transform: rotate()** — orbital arcs, scanning effects
4. **transform: translate()** — traveling dots along paths
5. **opacity** — reveal/fade, always via separate `reveal` keyframe for composability

## SVG Best Practices
- Paths start at mid-points so all corners are interior joins (no open stroke ends)
- Circle circumference: `2 * PI * r` (round up ~1 for dasharray overshoot)
- Use `stroke-linecap="round"` on connection lines
- Use `transform-box: fill-box` and `transform-origin: center` for scale/rotate on individual elements
- **Ghost outline (required):** under every animated path, draw the same path in the same colour at `stroke-width=".6"` and `stroke-opacity=".15"`, always visible. The animated path (stroke 1.8) draws in on top of it

## What NOT to Include
- No external scripts or dependencies
- No filled circles for pulse trails (use stroke-only rings instead)
- No ripple burst circles that expand independently from the main animation flow
- No `<script>` tags unless specifically needed for Figma capture

## File Naming
`{NN}_{Concept_Name}.html` — e.g., `01_Distribution_Channel.html`, `02_Monitor_V2.html`

## Figma Source
Pictogram SVG geometry comes from the Figma file: `Saratoga` (design/2jG7eOvuHBdLF7G9Fw8V9V). Extract node geometry and adapt to the animation system — do not use Figma SVG exports directly.
