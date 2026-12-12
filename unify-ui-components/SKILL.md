---
name: unify-ui-components
description: Compare two or more concrete EndGods UI consumers when deciding whether to share USS, UXML, presentation logic or approved art. Use for an ownership audit or requested consolidation.
---

# Shared UI components

Default to a read-only recommendation. For one consumer, use the screen owner. For a requested implementation, carry the authorized consumers through verification.

Start with `Docs/Knowledge/uitk_component_catalog.md` and the actual consumers. Identify the shared behavior, each screen’s geometry and the states that may diverge. Follow the [family audit](references/family-audit.md) only for decisions in scope. Existing approved components and state contracts take precedence over visual resemblance.

Report consumers, proposed owner, exceptions, risks and evidence gaps. When implementing, follow `ui-ux` and the UI pipeline. Verify the shared source and every affected consumer. A contact sheet or formal matrix is needed only on request or under the applicable acceptance contract.
