# SYNARKIA — Kingdom of Lights Design System v1

The monochrome visual identity for SYNARKIA — colors, typography, layout, motion, and atmosphere. An equilibrium of **art · science · religion**, "ancient futures."

This is the black-and-white counterpart to the lavender/saffron [SYNARKIA v1 system](https://github.com/synarkia/synarkia-design-system). Pick whichever fits the deliverable.

---

## Concept

Kingdom of Lights is a strictly monochrome system. No color — only light, shadow, and a single warm-paper white. Restraint is the entire point: the absence of accent color signals confidence and timelessness. Light is the only "color."

Mood: a cathedral observatory at night. Sacred geometry, slow rotation, breathing glows. Ancient and futuristic at once.

---

## Color Palette

Strictly monochrome — warm-neutral grays from near-black to warm paper white. No hue accents.

### Grounds (dark)

Ink — #060608 — Primary background, the void
Obsidian — #0B0B0E — Slightly raised surfaces
Graphite — #131317 — Cards, panels, elevated surfaces

### Light & text

Light — #F4F1E9 — Warm paper white: headings, primary text, key marks
Ash — #B6B3AB — Body text, lead paragraphs
Smoke — #74726D — Captions, eyebrows, tertiary info
Fog — #3A3A3F — Dividers, faint structure, low-emphasis lines

### Borders & lines

Default border: rgba(244, 241, 233, 0.10)
CTA border: rgba(244, 241, 233, 0.22)
Rule (divider): linear-gradient(90deg, transparent, #3A3A3F, transparent)

### Glow effects (light, never color)

Surface glow: radial-gradient(circle, rgba(244,241,233,0.16), transparent 68%), blurred 40px
Text glow: 0 0 28px rgba(244, 241, 233, 0.35)
Cursor light: 480px radial rgba(244,241,233,0.07), mix-blend-mode screen

Glows read as distant light sources — moonlight through stone.

---

## Typography

Three voices only. A light, almost weightless serif for display; a precise geometric sans for body; a mono for labels and structure.

### Font Stack

Display / Headings — Cormorant — 300 (light), often italic for lead text
The contemplative. Sacred, classical, weightless.

Body / Wordmark — Space Grotesk — 300–500
The precise. Modern, geometric, clear.

Labels / Eyebrows / Links / CTAs — IBM Plex Mono — 400, uppercase, widely tracked
The instrument. Technical, exact.

### Type Scale

Eyebrow — IBM Plex Mono — 11px — 400 — uppercase, letter-spacing 0.42em — Smoke
Mono label — IBM Plex Mono — 12px — 400 — letter-spacing 0.04em — Ash
Wordmark — Space Grotesk — 500 — uppercase, letter-spacing 0.5em
Display — Cormorant — clamp(3.2rem, 11vw, 10rem) — 300 — line-height 0.92, letter-spacing -0.015em
H1 — Cormorant — clamp(2.6rem, 6vw, 5rem) — 300 — line-height 1.02
H2 — Cormorant — clamp(2rem, 4.2vw, 3.4rem) — 300 — line-height 1.08
Lead — Cormorant — clamp(1.4rem, 2.4vw, 2rem) — 300 — italic — Ash
Body — Space Grotesk — 16px — 300 — line-height 1.78 — Ash
Body small — Space Grotesk — 14px — 300 — line-height 1.7 — Smoke
Link — IBM Plex Mono — 12px — uppercase, letter-spacing 0.18em — Ash → Light on hover
CTA — IBM Plex Mono — 12px — uppercase, letter-spacing 0.24em — pill, 1px border, inverts on hover

### Font Sources (all free, Google Fonts)

Cormorant: fonts.google.com/specimen/Cormorant
Space Grotesk: fonts.google.com/specimen/Space+Grotesk
IBM Plex Mono: fonts.google.com/specimen/IBM+Plex+Mono

---

## Layout & Composition

Generous negative space — silence around every element
Left-aligned text; centered for ceremonial / hero moments
Thin gradient rules (transparent → fog → transparent) instead of solid dividers
1px hairline borders at 10% light opacity
Sacred geometry as structure: circles, rings, intersections — slowly rotating
Asymmetric balance — stable but alive
Tables and panels: hairline borders, convert to stacked cards on mobile

---

## Motion & Interaction

Slow rotation — sacred geometry spins at 90–120s per revolution (one direction + one reverse)
Breathe — opacity drifts 0.55 → 1 over 6s, ease-in-out, for living elements
Draw — SVG strokes draw in via stroke-dashoffset
Cursor light — a soft 480px radial follows the pointer, screen blend (desktop only)
CTA hover — fills with Light, inverts to Ink text, 50px light bloom; 0.5s cubic-bezier(0.16, 1, 0.3, 1)
Links — Ash → Light over 0.4s

Everything moves slowly. Nothing announces itself. Light reveals.

---

## Atmosphere

Subtle grain overlay across the surface (~3% opacity, SVG fractal noise)
Radial light glows positioned asymmetrically — distant, blurred
Custom selection: Light background, Ink text
Overall: a cathedral observatory at night — stone, starlight, slow time.

---

## Brand Voice

Calm. Precise. Assertive. Unemotional but warm. (Shared across all SYNARKIA systems.)

Say less. Create gaps. Confidence through restraint.
The monochrome itself is the statement: nothing to prove, nothing to add.

> "Synarkia does not convince. Synarkia signals."

---

## CSS Custom Properties

```css
:root {
  /* Grounds */
  --color-ink: #060608;
  --color-obsidian: #0B0B0E;
  --color-graphite: #131317;

  /* Light & text */
  --color-light: #F4F1E9;
  --color-ash: #B6B3AB;
  --color-smoke: #74726D;
  --color-fog: #3A3A3F;

  /* Fonts */
  --font-cormorant: 'Cormorant', ui-serif, Georgia, serif;
  --font-grotesk: 'Space Grotesk', ui-sans-serif, system-ui, sans-serif;
  --font-mono: 'IBM Plex Mono', ui-monospace, monospace;
}
```

See [tokens.css](tokens.css) for the full token set plus the `.kl-*` utility classes (display, h1/h2, lead, body, rule, glow, cta, link, rotate, breathe, cursor-light).

---

## AI Design Prompt (copy-paste ready)

```
Design for SYNARKIA "Kingdom of Lights" — a strictly monochrome, black-and-white
system in equilibrium of art, science and religion ("ancient futures"). No color.
Near-black grounds (#060608, #0B0B0E, #131317) and one warm paper white (#F4F1E9),
with warm grays Ash (#B6B3AB), Smoke (#74726D), Fog (#3A3A3F). Cormorant light (300),
often italic, for display and headings; Space Grotesk for body; IBM Plex Mono,
uppercase and widely tracked, for labels and CTAs. Sacred geometry that slowly
rotates, breathing light glows, thin gradient rules, generous negative space,
subtle grain. Mood: a cathedral observatory at night — stone, starlight, slow time.
Light is the only color.
```

---

v1 · June 2026
