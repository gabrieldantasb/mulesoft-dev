---
name: dataweave-scripting
description: Use when writing, reading, or debugging DataWeave (DWL) transformation scripts in a Mule 4 project — syntax reference, common functions, and patterns for JSON/XML/CSV/Java transformations.
---

# DataWeave Scripting

Reference for DataWeave 2.0, the transformation language used in Mule 4.

## Script structure

```dw
%dw 2.0
input payload application/json
output application/json
var threshold = 100
---
payload filter ($.amount > threshold)
```

- `%dw 2.0` header is mandatory.
- `input <var> <mime-type>` is optional (Mule usually infers it) but pin it when the incoming type is ambiguous.
- `output <mime-type>` is mandatory and determines both parsing and serialization.
- Everything after `---` is the body expression.

## Core functions to prefer over manual logic

| Task | Function |
|---|---|
| Transform each element | `map`, `mapObject` |
| Filter elements | `filter` |
| Aggregate to a single value | `reduce` |
| Bucket by key | `groupBy` |
| Extract one field from each element | `pluck` |
| Combine two collections | `++`, `zip` (via `map` over indices) |
| Deduplicate | `distinctBy` |
| Flatten nested arrays | `flatten` |

Avoid recursive custom functions unless the built-ins genuinely can't express the logic — they're harder to review and usually slower.

## Null / optional safety

- `payload.field default 'fallback'` instead of manual `if (payload.field == null)`.
- `payload.field?` safe navigation to avoid errors on missing intermediate objects.
- `(payload.field) is empty` handles both `null` and empty string/array/object.

## Type coercion

- `as String`, `as Number`, `as Date { format: "yyyy-MM-dd" }` for explicit coercion — don't rely on implicit coercion in comparisons.
- `as String {format: "#,##0.00"}` for number formatting.

## Reusable modules

Extract shared transform logic into `.dwl` files under `src/main/resources/dw/`, then:

```dw
import * from dw::MyModule
```

Prefer this over copy-pasting the same transform across multiple flows.

## Common pitfalls

- Comparing `Number` to `String` silently fails matches — coerce explicitly.
- `orderBy` is ascending by default; use `orderBy (-$.field)` or wrap with a custom comparator for descending.
- XML output requires a single root element — wrap multi-element output accordingly.
- Large payloads: avoid `read()`/`readUrl()` inside a `map` (re-parses per iteration); parse once outside the loop.
