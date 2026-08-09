# 梅style UI visual system

## Contents

1. Visual idea
2. Composition
3. Color and light
4. Typography
5. Surfaces and controls
6. Product imagery
7. Motion
8. Anti-patterns

## 1. Visual idea

Build a calm near-future interface that feels like an editorial product campaign becoming usable software. Balance three qualities:

- **Quiet architecture:** warm-white space, confident margins, large rounded boundaries.
- **Optical energy:** cyan, mint, sky blue, and violet light behaving like a refracted acrylic lens.
- **Tactile subject:** a physical object or character with believable texture, shadow, and scale.

The result should feel premium, playful, and humane rather than corporate or science-fictional.

## 2. Composition

Use a desktop-first 3:2 composition, normally designed around 1536 × 1024.

- Outer page: soft light-grey field with 24–40 px breathing room.
- Main shell: 28–40 px radius, warm white, approximately 94–97% of viewport width.
- Header: brand left, three compact links centered, circular action right.
- Hero: asymmetric split. Copy uses roughly 38–48% of the width; subject and optical field use 52–68%.
- Headline: two or three short lines. Preserve the approved wrap exactly.
- Primary subject: occupy 42–58% of viewport height on landing pages and up to 70% on detail pages.
- Bottom dock: float near the lower center; do not pin flush to the viewport edge.

Use overlap to connect sections. Avoid equal-width card grids in the hero.

## 3. Color and light

Start with these ranges, then sample from the accepted concept:

| Role | Suggested value |
| --- | --- |
| Page background | '#ecebe9' |
| Shell | '#fbfaf8' |
| Ink | '#0a0a0b' |
| Muted ink | '#68686c' |
| Hairline | 'rgba(12, 12, 15, .12)' |
| Mint | '#a8f7e8' |
| Cyan | '#55dbe7' |
| Sky | '#55bdf5' |
| Violet | '#8f68ff' |

Build one dominant optical field from a broad mint-to-cyan gradient with a smaller sky/violet edge. Add a low-opacity bloom under it. Keep the rest of the interface neutral.

Do not distribute rainbow gradients across every control.

## 4. Typography

Use a clean geometric grotesk or a high-quality system sans stack.

- Display: 88–150 px at 1536 px viewport width.
- Display weight: 700–850.
- Display line-height: 0.84–0.96.
- Navigation: 13–16 px, medium weight, uppercase.
- Supporting copy: 18–24 px, line-height 1.35–1.55.
- Labels and specifications: 11–14 px.
- Product price: 38–52 px.

Favor black type on warm white. Use optical color for fields and selected controls, not body text.

## 5. Surfaces and controls

- Primary CTA: black capsule with white text and a right arrow.
- Top action: black circular button, 52–60 px.
- Bottom dock: rounded white or lightly translucent bar, subtle border, soft shadow.
- Cards: large, sparse, and lightly translucent only when placed over the optical field.
- Selected states: black fill, cyan fill, or a crisp 2 px ink outline.
- Icons: simple 1.5–2 px line icons. Avoid mixing icon families.

Use blur only where an actual layer sits over imagery or light.

## 6. Product imagery

Keep the subject recognizable to the supplied reference:

- Preserve silhouette, proportions, signature color, face, material, and imperfections.
- Render front, profile, rear, and three-quarter/detail views when a product detail page requires angle switching.
- Use a consistent camera height, lens feel, ground plane, and light direction across all angles.
- Keep the product on transparent background or a removable high-chroma background for implementation.
- Preserve a clean contact shadow as a separate visual treatment where possible.

Do not fake multiple angles by mirroring a single view when asymmetry matters.

## 7. Motion

Use short, asynchronous motion:

- 450–800 ms hero reveal.
- 180–260 ms control feedback.
- 600–1000 ms optical field drift.
- 2–5% product parallax at most.

Animate transforms and opacity. Respect 'prefers-reduced-motion'.

## 8. Anti-patterns

Reject:

- Dark cyberpunk dashboards by default.
- A card around every piece of information.
- More than two blur-heavy layers in one viewport.
- Tiny pale-grey text on gradients.
- Random decorative circles, stars, or grid lines without compositional purpose.
- Generic SaaS metrics unless the product requires them.
- Full-page screenshot backgrounds pretending to be implemented UI.
- Unapproved copy changes that alter the layout.
