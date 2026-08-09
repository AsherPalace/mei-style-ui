---
name: mei-style-ui
description: "Design and implement premium image-first web interfaces with the 梅style UI visual language: warm-white architectural shells, cyan–mint–violet optical fields, oversized editorial typography, product-led 3D imagery, restrained glass controls, and exact screenshot-to-code visual QA. Use when users mention 梅style UI, 梅styleUI, Mei style UI, futuristic optical UI, image-first website design, generate concepts before coding, or ask to turn an object, character, product photo, or approved UI image into a polished PC website with secondary and tertiary pages."
---

# 梅style UI

Create the visual target first. Implement only after the target is accepted. Treat the accepted image as the visual contract.

## Load the right references

- Read [style-system.md](references/style-system.md) before creating any concept or interface.
- Read [prompt-library.md](references/prompt-library.md) when writing image-generation prompts.
- Read [workflow.md](references/workflow.md) for multi-page or image-to-code work.
- Read [qa-checklist.md](references/qa-checklist.md) before declaring an implementation complete.
- Copy [style-tokens.css](assets/style-tokens.css) when a static HTML/CSS build benefits from a starter token set. Adapt tokens to the accepted concept instead of preserving defaults blindly.

## Follow the image-first contract

1. Inspect every supplied product image, UI reference, logo, and content constraint.
2. Separate references by role:
   - Product identity controls shape, material, color, and recognizable details.
   - UI references control layout, typography, light, color, material, and interaction style.
3. Summarize a short visual brief covering product story, page hierarchy, dominant composition, palette, typography, and required pages.
4. Generate the primary screen concepts before writing production UI:
   - Homepage or landing screen.
   - Collection, catalogue, dashboard, or equivalent second-level screen.
   - Product, object, article, or equivalent third-level detail screen.
   - Generate a standalone multi-angle product sheet when the implementation needs reusable product assets.
5. Present the concepts and pause for selection or revision. If the user explicitly authorizes a fully autonomous pass, select the strongest coherent set after internal visual comparison.
6. Preserve approved concepts as immutable references.
7. Implement the interface with real HTML/CSS/JS or the requested framework. Do not use a full-screen screenshot as the webpage.
8. Recreate layout, surfaces, typography, controls, gradients, and responsive behavior in code. Use generated or supplied imagery only for content that cannot be reproduced faithfully as code.
9. Capture browser screenshots at the target PC viewport and compare them with the accepted concepts in the same visual QA pass.
10. Iterate until no material mismatch remains.

## Apply the visual language

- Use a soft neutral page field containing one large warm-white rounded application shell.
- Let one cyan–mint–violet optical field organize the composition. Give it depth with soft bloom, a narrow violet refraction edge, and restrained transparency.
- Make the object or character the dominant visual anchor. Prefer generous scale, clear silhouette, believable material, and a grounded shadow.
- Use oversized black geometric sans-serif headlines with tight line-height and quiet grey supporting copy.
- Keep navigation sparse. Use small uppercase labels, thin line icons, a black circular arrow action, and a floating white or translucent bottom dock.
- Compose asymmetrically: editorial copy on one side, immersive object field on the other, with deliberate overlap.
- Prefer large modules and empty space over grids of small cards.
- Keep glass effects selective. One or two optical surfaces are stronger than universal blur.
- Use English interface copy unless the user requests another language.

## Protect fidelity

- Match the accepted viewport, shell bounds, headline wraps, product scale, product baseline, gradient footprint, dock position, and visible copy before polishing details.
- Keep product imagery independent from the background so it can move, scale, recolor, and switch angles.
- Rebuild icons as simple SVG or CSS when practical.
- Avoid generic dashboard styling, neon overload, gamer HUD decoration, excessive pills, noisy grain, and tiny low-contrast text.
- Do not claim “pixel perfect” without a browser screenshot comparison.

## Implement meaningful interactions

Make visible controls functional where reasonable:

- Navigation changes pages and active state.
- Catalogue filters and product selectors update the featured object.
- Angle selectors change the displayed product view.
- Quantity controls update their value.
- Primary actions provide visible feedback.
- Respect reduced-motion preferences.

## Deliver

Provide:

- The accepted concept images.
- The implemented entry page and page hierarchy.
- A short interaction path that was tested.
- The target viewport.
- The remaining intentional deviations, if any.
- Final browser screenshots placed together for quick comparison.
