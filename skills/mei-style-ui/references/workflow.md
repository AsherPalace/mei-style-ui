# Image-first design-to-code workflow

## Contents

1. Inputs
2. Visual brief
3. Concept generation
4. Approval gate
5. Asset preparation
6. Implementation
7. Browser comparison
8. Multi-page consistency

## 1. Inputs

Collect or infer:

- Product or character reference.
- UI inspiration references.
- Required pages and hierarchy.
- Target platform and viewport.
- Required language and exact copy.
- Required interactions.
- Technical stack and output location.

When the user supplies both a product photo and UI screenshots, never blend their roles. Preserve the product from the photo; derive the interface language from the UI screenshots.

## 2. Visual brief

Write a compact internal brief:

- Story in one sentence.
- Primary subject.
- Hero composition.
- Color field.
- Type behavior.
- Surface material.
- Page list.
- Interaction list.
- Prohibited motifs.

Do not start implementation from a vague adjective list.

## 3. Concept generation

Generate pages in this order:

1. Homepage to establish the system.
2. Collection or second-level page to prove reusable information architecture.
3. Detail or third-level page to prove product interaction and content density.
4. Additional views only after the system is coherent.

Generate each screen at the final target aspect ratio. Keep the same brand, header, optical field logic, typography, icon family, and dock across the set.

## 4. Approval gate

Show the concepts before implementation. Ask for selection or correction in one short message.

Treat any accepted concept as frozen. Preserve its visible:

- Copy.
- Headline wrapping.
- Shell proportions.
- Product scale and position.
- Gradient footprint.
- Navigation geometry.
- Major control placement.

If the user rejects a concept, revise the image first. Do not try to solve a rejected visual direction in code.

## 5. Asset preparation

Create implementation assets only after approval:

- Generate or isolate product views.
- Remove chroma background or create transparency.
- Crop views consistently.
- Export optimized PNG/WebP variants.
- Recreate icons as SVG where practical.

Do not crop the entire approved UI concept into a page background.

## 6. Implementation

Build the shell and optical field first, then typography, subject, supporting surfaces, controls, and motion.

Recommended order:

1. Global tokens and reset.
2. Outer stage and shell.
3. Header and navigation.
4. Hero grid and headline.
5. Optical field.
6. Product asset positioning.
7. Product card or data module.
8. Bottom dock.
9. Secondary and tertiary page variants.
10. Interaction state and reduced motion.

Use semantic HTML and real links. Keep CSS variables centralized. Implement all repeated elements once.

## 7. Browser comparison

At the target viewport:

1. Capture the implemented page.
2. View the accepted concept and screenshot in the same QA pass.
3. Compare at least:
   - Shell bounds and corner radius.
   - Header positions.
   - Headline size, width, and wrap.
   - Subject scale, top, baseline, and horizontal anchor.
   - Optical field bounds and color balance.
   - Bottom dock width and vertical position.
   - Visible copy and selected states.
4. Fix high-impact geometry before shadows or micro-details.
5. Recapture after every material change.

Do not use memory as the comparison surface.

## 8. Multi-page consistency

Verify that every page shares:

- Shell geometry.
- Header positions.
- Navigation active-state behavior.
- Core type family.
- Optical color signature.
- Icon stroke weight.
- Control radii.
- Bottom dock geometry.

Allow pages to vary in composition. A coherent system does not require identical templates.
