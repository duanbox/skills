---
name: game-ui-designer
description: Resolve open EndGods UI decisions about art direction, references, typography, hierarchy, states, navigation, accessibility or feedback. Use for new designs, aesthetic polish and player-facing review.
---

# Player experience and visual direction

Work from the player's goal, current screen, approved reference and relevant brief. Check `Docs/Knowledge/fonts.md` for actual text roles and display size. Consult DESIGN.md, the UI guide or the UI pipeline when a visual choice depends on them.

For a new screen, major component redesign or aesthetic polish, follow the [agreed reference method](references/art-direction-and-references.md). Retain Beautiful UI, beUI, Rare UI, Transitions.dev, shadcn/ui and Dribbble as the agreed sources. Reuse relevant inspected examples. Connect each finding to a visible problem, a concrete reference detail and an EndGods treatment.

Decide only the affected hierarchy, states, navigation, focus, timing, accessibility and data ownership. Include exceptional states and exits where relevant. For review, order findings by severity and identify the screen, state and evidence. Flag unresolved choices that could change the outcome.

With an approved direction and implementation request, proceed directly to `ui-ux`. UXML/USS own UITK structure and presentation. Preserve host references, remaining uGUI ownership, approved assets and shared components. Design advice alone authorizes no implementation, new gameplay contract, parallel primitive or asset promotion.
