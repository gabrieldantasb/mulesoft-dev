---
description: Run and/or scaffold MUnit tests for a Mule flow
---

Run or create MUnit tests for: $ARGUMENTS

If tests already exist under `src/test/munit/`, run them with:
`mvn clean test -Dmunit.test=<test-file-pattern>`

If tests need to be created:
- Mirror the flow file structure: a flow in `src/main/mule/orders-process.xml` gets tests in `src/test/munit/orders-process-test-suite.xml`.
- Use `munit:test` per scenario (happy path, validation error, downstream timeout/failure, empty payload).
- Mock external calls with `munit-tools:mock-when` keyed on processor + attributes, not blanket mocks of the whole flow.
- Assert on payload shape with `munit-tools:assert-that` / MunitTools matchers, and assert error handling paths raise the expected `error-type`.
- Keep test data fixtures under `src/test/resources/` rather than inlining large payloads in the XML.

Report a summary of pass/fail results and coverage gaps after running.
