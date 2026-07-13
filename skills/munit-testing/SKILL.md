---
name: munit-testing
description: Use when writing or reviewing MUnit tests for Mule 4 flows — test suite structure, mocking connectors, and assertions.
---

# MUnit Testing

MUnit is Mule's native test framework, XML-based and run via the `munit-maven-plugin`.

## File layout

Mirror the main flow structure:
- Flow: `src/main/mule/orders-process.xml`
- Test: `src/test/munit/orders-process-test-suite.xml`
- Fixtures: `src/test/resources/orders/*.json`

## Test suite skeleton

```xml
<mule xmlns:munit="http://www.mulesoft.org/schema/mule/munit"
      xmlns:munit-tools="http://www.mulesoft.org/schema/mule/munit-tools">

  <munit:test name="orders-process-happy-path-test" description="Valid order returns 200 with confirmation">
    <munit:behavior>
      <munit-tools:mock-when processor="http:request">
        <munit-tools:with-attributes>
          <munit-tools:with-attribute whereValue="#[vars.downstreamUrl]" attributeName="url"/>
        </munit-tools:with-attributes>
        <munit-tools:then-return>
          <munit-tools:payload value="#[readUrl('classpath://orders/downstream-success.json', 'application/json')]"/>
        </munit-tools:then-return>
      </munit-tools:mock-when>
    </munit:behavior>
    <munit:execution>
      <flow-ref name="orders-process-flow"/>
    </munit:execution>
    <munit:validation>
      <munit-tools:assert-that expression="#[payload.status]" is="#[MunitTools::equalTo('CONFIRMED')]"/>
    </munit:validation>
  </munit:test>
</mule>
```

## Mocking principles

- Mock at the processor boundary (`mock-when` on `http:request`, `db:select`, etc.), not the whole flow — otherwise you're not testing the flow's actual logic.
- Key mocks on specific attributes (URL, query params) so a test doesn't silently match the wrong call.
- Use `munit-tools:verify-call` to assert a downstream call happened (or didn't) when that's the behavior under test.

## Minimum coverage per flow

1. Happy path.
2. At least one validation/bad-input error scenario.
3. At least one downstream failure scenario (timeout, 5xx, connection error) — asserts the flow's error handler behaves correctly (right status code, right error type propagated/consumed).

## Running tests

```
mvn clean test
mvn clean test -Dmunit.test=orders-process-test-suite
```

## Common pitfalls

- Forgetting `munit-tools:mock-when` on an outbound call causes the test to attempt a real network/DB call — tests should never depend on live external systems.
- Asserting only on HTTP status and ignoring payload shape lets regressions in the DataWeave transform slip through.
- Not resetting/parameterizing mocks between `munit:test` blocks in the same suite when they share setup — prefer `munit:before-test` for shared mock setup, and keep per-test mocks scoped to that test.
