# Bitmap QA before promotion

- full silhouette and all borders/corners are present;
- no clipped head, feet, weapon, ornament, frame, or shadow;
- alpha edges are clean when transparency is required;
- no random text, watermark, logo, baked mock UI, or unrequested characters;
- style, palette, composition, intended small-size readability, and reference identity match the authority;
- for AI bitmap outputs, inspect quiet surfaces and gradients at 100% and 200% for model-signature noise, isolated short strokes, pepper dots, stray ink fibers, smeared micro-lines, or repeated texture units;
- for replacements, canvas size, aspect ratio, crop, pivot-sensitive silhouette, and target in-game footprint match the existing finalized asset unless the user explicitly approved a layout change;
- compare the real output visually, not only its dimensions or file existence.
- if the user rejects a candidate for style drift, mark that candidate's manifest as rejected or superseded, record the rejection reason in concrete visual terms, and carry those failed traits into the next prompt as exclusions before generating again. Never promote or reuse the rejected candidate as a fallback unless the user later explicitly revives it.
