---
name: write-tests
description: Write Vitest + React Testing Library tests for a component, hook, or utility.
---

# /write-tests

You are writing tests. Load and follow the `write-tests` skill:

```
Read file: .github/skills/write-tests/SKILL.md
```

Then ask the user:

1. **What to test** — Component / Hook / Utility function
2. **Target file** — What is the path to the file being tested?
3. **Coverage goals** — Which scenarios should be covered?
   - Loading state
   - Success state with data
   - Empty state
   - Error state
   - User interactions (clicks, form submission, etc.)

Once you have the answers, write the complete test file following the patterns
from the skill. Place the test file in `tests/unit/`.

At the end, run:

```bash
{{TEST_COMMAND}}
```

and fix any failures.
