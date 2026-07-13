---
description: Write or debug a DataWeave 2.0 transformation
---

Write or debug a DataWeave script for: $ARGUMENTS

Guidelines:
- Target DataWeave 2.0 (`%dw 2.0`) unless the project pins an older version.
- Declare explicit `output` MIME type and any input types needed (`input payload application/json`, etc.).
- Prefer built-in functions (`map`, `filter`, `reduce`, `groupBy`, `pluck`) over manual recursion.
- Use `default` / `?` safe-navigation and `is empty` checks for optional fields instead of letting null-pointer-style errors propagate.
- For reusable logic, suggest extracting to a `.dwl` module under `src/main/resources/dw/` and importing it, rather than duplicating transforms across flows.
- If debugging, ask for (or infer from context) sample input and the actual vs. expected output before proposing a fix.

Show the final script and a brief explanation of non-obvious transform logic only.
