---
name: mule-flows-design
description: Use when designing, splitting, naming, or reviewing Mule 4 flow/sub-flow structure and project layout — clean-code priorities re-ranked for how AI coding agents actually read and navigate a codebase (chunked reads, grep-based search, limited context attention), adapted from "Clean Code for AI Agents" to Mule 4 projects.
---

# Mule Flow Design for Agent-Readable Codebases

Source: adapted from [Clean Code for AI Agents](https://akitaonrails.com/en/2026/04/20/clean-code-for-ai-agents/), which re-ranks classic clean-code principles by how much they actually help an AI agent (chunked file reads, grep-based navigation, context that degrades across a long window) rather than by traditional readability. Applied here to Mule 4 flow design.

## 1. Small flows, small files (most important)
A flow doing more than ~5-7 processors' worth of distinct concerns should be split into named sub-flows. Keep each XML file under ~300 lines — split by resource/capability instead of one mega file:
`orders-create-flow.xml`, `orders-cancel-flow.xml`, not a single `orders.xml` holding every flow for the API. A large flow that must be read in truncated chunks is as costly for an agent as a giant function is for a human.

## 2. Single Responsibility per flow
A flow should do one thing — validate, or orchestrate, or transform — not all three inline. Extract validation and transformation into dedicated sub-flows so each piece can be understood, tested, and grepped for in isolation. Name private sub-flows for their one job: `validate-order-payload-sub-flow`, never `helper-sub-flow`.

## 3. Meaningful, searchable names
Generic names return too many grep hits to be useful: `process-flow`, `handler-flow`, `data`, `temp`. Name flows, sub-flows, and DataWeave/Mule variables for exactly what they do — `enrich-order-with-customer-flow`, `orderTotal` — so a grep for the name reliably lands on the right place, and an agent (or teammate) scanning file/flow names can guess purpose without opening them.

## 4. Comments and `doc:description` capture WHY, not WHAT
Use `doc:description` or XML comments to record the *reason* behind a non-obvious choice — why a retry count is 5, why a field gets remapped, what production incident a null-check guards against — not to restate what the element already says. Skip `<!-- set the payload -->` above a `set-payload`; the element name already says that. When a flow works around a quirky upstream system, note it inline (e.g. `<!-- legacy SOAP service returns HTTP 200 with an error body on failure — see INC-4821 -->`) so nobody "fixes" it back into a bug.

## 5. Explicit typing in DataWeave and API specs
Declare `output`/`input` MIME types explicitly in every DataWeave script. Define request/response shapes explicitly in RAML/OAS rather than leaving payloads untyped, so the contract is readable from the spec instead of requiring a trace through runtime behavior.

## 6. DRY via shared sub-flows and DW modules
Duplicated validation, transformation, or error-handling logic across flows should be extracted into a shared sub-flow or `.dwl` module (see the `dataweave-scripting` skill). Duplication is harder to notice and keep in sync across files than a human skimming would assume — an agent working on one copy has no signal that three others exist. Reference one shared global error handler from all flows instead of copy-pasting `error-handler` blocks.

## 7. MUnit tests the agent can actually run
Every flow needs a corresponding MUnit suite runnable via `mvn clean test` with no manual DB seeding and no live credentials (mock connectors — see the `munit-testing` skill). Name suites predictably (`<flow-name>-test-suite.xml`) so a suite can be found by pattern-matching the flow's file name, and running the test suite is a real correctness signal, not a formality.

## 8. Predictable project structure
Follow the standard Mule Maven layout (`src/main/mule`, `src/main/resources/dw`, `src/test/munit`) — don't invent a custom directory scheme. Keep global configs in one `global.xml`, not scattered per flow. Anyone (or anything) unfamiliar with the project should be able to guess where a given flow, transform, or test lives.

## 9. Config via `config-ref`, not hardcoded
Never hardcode connector config (URLs, credentials) inline in a flow — always reference a named global config (see the `mule4-connectors` skill). This is Mule's equivalent of dependency injection: it's what lets MUnit mock the connector cleanly instead of needing a live system.

## 10. Avoid deep nesting of `choice` / `scatter-gather`
More than two levels of nested `<choice>` or nested `scatter-gather` in one flow is a signal to extract a sub-flow. Prefer early-exit patterns — validate and error out first, then handle the main path — over wrapping the whole flow body in a `choice`. Deeply nested XML costs as much mental parsing effort for an agent as deeply nested code does.

## 11. Errors carry context
Error messages and `raise-error` bodies should include the actual failing value and what was expected, not just `"Invalid order"` — e.g. `"Invalid order: orderId '#[payload.orderId]' does not match required pattern ORD-\d{6}"`. This is what both on-call engineers and an agent debugging a failed MUnit test read first, so make it count.

## 12. Formatting — least important, but stay consistent
Run Anypoint Studio's auto-format (or the project's configured Maven formatter) before committing rather than hand-tuning XML indentation. Consistency is what matters here, not the specific style chosen.

## 13. Skip obvious comments
Don't caption self-explanatory elements (`<!-- log a message -->` above a `<logger>`). It adds nothing and wastes review time and tokens.

## Project-level meta-documentation
- Maintain a `CLAUDE.md` (or `AGENTS.md`) at the project root listing: the flow-size/nesting thresholds above, how to run MUnit tests, how to run the formatter, the global error-handling convention, and any project-specific quirks (custom connectors, non-standard directories). Keep it short and imperative — an agent reads it before most tool calls, so every line costs tokens on every read.
- Keep the README's architecture section current with a diagram (ASCII or Mermaid) of the API-led layering (see the `api-led-design` skill) and which System APIs back which Process APIs — the fastest way for an agent or a new engineer to orient before touching a flow.
- Prefer structured (JSON) logging via `log4j2.xml` over prose `<logger>` messages wherever the log is meant to be machine-parsed (correlation IDs, transaction IDs as named fields) — cheaper for both log aggregators and agents to parse than free-text.
- Keep a single working command (`mvn clean install` / `mvn clean test`) that validates the whole project from a clean checkout — the Mule equivalent of an idempotent setup script, runnable without manual steps by an agent or a new hire.
