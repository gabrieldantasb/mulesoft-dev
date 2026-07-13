---
description: Scaffold a new Mule 4 flow with error handling and logging
---

Create a new Mule 4 flow based on the user's description: $ARGUMENTS

Requirements:
- Use Mule 4 XML syntax (`http://www.mulesoft.org/schema/mule/core` and relevant module namespaces).
- Name the flow descriptively in `kebab-case` ending in `-flow` (or `-sub-flow` for reusable sub-flows).
- Include a `<error-handler>` referencing a shared global error handler if one exists in the project; otherwise scaffold an `on-error-propagate` / `on-error-continue` block appropriate to the use case.
- Add `<logger>` components at flow entry/exit with meaningful `message` and `category` attributes.
- Place the flow in the correct file under `src/main/mule/` following the project's existing naming convention (check for an existing `*-api.xml`, `*-orchestration.xml`, or similar pattern before creating a new file).
- If the flow calls a connector, prefer configuring a reusable global connector config in `global.xml` over inline config.
- Follow API-led connectivity layering (System/Process/Experience) if the project is structured that way — ask which layer the flow belongs to if it's unclear.

After scaffolding, summarize what was created and flag any assumptions made.
