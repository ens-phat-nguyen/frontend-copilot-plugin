---
name: scaffold-feature
description: Scaffold a complete new feature end-to-end — container, page, route, permissions, and i18n keys.
---

# /scaffold-feature

You are scaffolding a complete new feature. Load and follow the `scaffold-feature` skill:

```
Read file: .github/skills/scaffold-feature/SKILL.md
```

Then ask the user:

1. **Feature name** — What is the feature called? (e.g., "Referrals", "Billing", "Staff")
2. **Does it need permission guards?** — Yes / No
3. **Does it need a list view?** — Yes / No
4. **Does it need a create/edit form?** — Yes / No

Once you have the answers, follow the 5-step scaffold workflow from the skill exactly.

At the end, run:

```bash
{{CHECK_TYPES_CMD}}
```

and report any TypeScript errors.
