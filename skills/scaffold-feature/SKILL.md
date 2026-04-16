---
name: scaffold-feature
description: >
  Use when building a new feature end-to-end from scratch. Triggers on: "add
  feature", "create feature", "new module", "new page", "scaffold X feature",
  "create a new section for X", "add a new domain". This skill covers the full
  5-step workflow: container folder, page wrapper, route, permission guard, and
  i18n keys.
---

# scaffold-feature

A 5-step workflow for adding a complete new feature. Each step is mandatory —
missing any one causes broken routes, blank pages, or missing permissions.

---

## When to Use

- Creating a brand new feature domain (e.g., Referrals, Billing, Staff)
- Adding a new top-level page to the navigation
- Building a feature that needs its own route, permissions, and container

---

## Required Workflow

**Follow steps in order. Do not skip.**

### Step 1 — Scaffold the container folder

Create the feature folder under `{{CONTAINERS_PATH}}/<FeatureName>/` with this
exact structure:

```
{{CONTAINERS_PATH}}/<FeatureName>/
├── components/
│   └── <FeatureName>List/
│       ├── index.tsx      ← main list/view component
│       └── index.ts       ← re-export
├── hooks/
│   └── use<FeatureName>List.ts  ← data + business logic
├── interfaces/
│   └── index.ts           ← TypeScript types scoped to this feature
└── utils/                 ← (create only if needed)
    └── <feature>-helpers.ts
```

Component files and their parent folders use the same `PascalCase` name.
Hook files use `camelCase` with `use` prefix. Utility files use `kebab-case`.

See [folder-structure.md](references/folder-structure.md) for annotated file templates.

### Step 2 — Create the page wrapper

Create a thin page file at `{{PAGES_PATH}}/<feature-name>/index.tsx`.
Pages render only a layout + container — no business logic.

```tsx
// {{PAGES_PATH}}/referrals/index.tsx
import {{LAYOUT_COMPONENT}} from '{{LAYOUT_IMPORT_PATH}}';
import ReferralList from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Referrals/components/ReferralList';

export default function ReferralsPage() {
  return (
    <{{LAYOUT_COMPONENT}}>
      <ReferralList />
    </{{LAYOUT_COMPONENT}}>
  );
}
```

### Step 3 — Register the route

Add the route in `{{ROUTERS_FILE}}`:

```tsx
// 1. Add the import at the top with other page imports
import ReferralsPage from '{{PATH_ALIAS}}{{PAGES_PATH}}/referrals';

// 2. Add the route entry inside the router children array
{
  element: <ReferralsPage />,
  path: 'referrals',
},
```

See [routing.md](references/routing.md) for the full router structure and
permission-gated route patterns.

### Step 4 — Add permission guard (if required)

If the feature requires role/permission checking, wrap the page element with
`ProtectedPermission`:

```tsx
{
  element: (
    <ProtectedPermission
      access={{ roles: ['ADMIN'], permission: ['VIEW_REFERRALS'] }}
      element={<ReferralsPage />}
    />
  ),
  path: 'referrals',
},
```

### Step 5 — Add i18n keys

Add all user-visible strings for the new feature to `{{LOCALES_PATH}}`.
Use dot-notation keys grouped by feature:

```json
{
  "referrals": {
    "title": "Referrals",
    "columns": {
      "patientName": "Patient Name",
      "referralDate": "Referral Date",
      "status": "Status"
    },
    "actions": {
      "create": "Create Referral",
      "delete": "Delete Referral"
    },
    "messages": {
      "createSuccess": "Referral created successfully",
      "deleteSuccess": "Referral deleted successfully"
    }
  }
}
```

After adding keys, run the scanner:

```bash
{{I18N_SCAN_CMD}}
```

---

## Checklists

### Full feature scaffold

```
- [ ] {{CONTAINERS_PATH}}/<FeatureName>/components/<FeatureName>List/index.tsx created
- [ ] {{CONTAINERS_PATH}}/<FeatureName>/components/<FeatureName>List/index.ts created (re-export)
- [ ] {{CONTAINERS_PATH}}/<FeatureName>/hooks/use<FeatureName>List.ts created
- [ ] {{CONTAINERS_PATH}}/<FeatureName>/interfaces/index.ts created
- [ ] {{PAGES_PATH}}/<feature-name>/index.tsx created (thin page wrapper)
- [ ] Route added to {{ROUTERS_FILE}} (import + children entry)
- [ ] ProtectedPermission added if feature is role-restricted
- [ ] i18n keys added to {{LOCALES_PATH}} under feature namespace
- [ ] {{I18N_SCAN_CMD}} run — no missing keys
- [ ] {{CHECK_TYPES_CMD}} — no TypeScript errors
```

---

## Rules

| Rule | Detail |
| ---- | ------ |
| ✅ Pages are thin | Pages render only `<{{LAYOUT_COMPONENT}}>` + container component — no logic |
| ✅ Logic in hooks | All data fetching and business logic lives in `{{CONTAINERS_PATH}}/<Feature>/hooks/` |
| ✅ Use `{{PATH_ALIAS}}` aliases | Never use relative `../../../` for cross-module imports |
| ❌ No logic in pages | `{{PAGES_PATH}}/` is for route entry points only |
| ❌ No shared code in containers | Cross-feature code goes to `{{SHARED_PATH}}/` |

---

## Assets (copy-paste templates)

- [ContainerHook.ts.template](assets/templates/ContainerHook.ts.template)
- [PageWrapper.tsx.template](assets/templates/PageWrapper.tsx.template)
- [Interface.ts.template](assets/templates/Interface.ts.template)

## References

- [folder-structure.md](references/folder-structure.md) — Annotated container folder template
- [routing.md](references/routing.md) — Route registration and permission guard wiring
