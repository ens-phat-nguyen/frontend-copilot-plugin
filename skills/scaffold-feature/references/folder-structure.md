# Folder Structure Reference

## Annotated container folder template

```
{{CONTAINERS_PATH}}/<FeatureName>/
│
├── components/                          ← UI components for this feature
│   ├── <FeatureName>List/               ← Main list/view component
│   │   ├── index.tsx                    ← Component file (default export)
│   │   └── index.ts                     ← Re-export: export { default } from './index.tsx'
│   │
│   ├── <FeatureName>Detail/             ← Detail view (if needed)
│   │   ├── index.tsx
│   │   └── index.ts
│   │
│   └── <FeatureName>Form/               ← Create/Edit form (if needed)
│       ├── index.tsx
│       └── index.ts
│
├── hooks/                               ← All business logic and data fetching
│   ├── use<FeatureName>List.ts          ← List data hook (wraps useTableControl)
│   ├── use<FeatureName>.ts              ← Single entity hook (wraps Apollo query)
│   ├── use<FeatureName>Form.ts          ← Form submit hook (wraps mutation)
│   ├── useConvert<FeatureName>Form.ts   ← Form→API type conversion
│   └── use<FeatureName>Columns.tsx      ← Table column definitions
│
├── interfaces/
│   └── index.ts                         ← TypeScript types/interfaces for this feature
│                                         (domain types, form value types, hook return types)
│
└── utils/                               ← (create only when needed)
    └── <feature>-helpers.ts             ← Pure helper functions (no hooks, no side effects)
```

## File responsibilities

| File | Responsibility |
| ---- | -------------- |
| `components/*/index.tsx` | JSX only — no direct Apollo calls, no business logic |
| `hooks/use*List.ts` | Wraps `{{TABLE_CONTROL_HOOK}}`, exposes `tableProps`, `loading` |
| `hooks/use*Form.ts` | Owns the `Form.useForm()` instance, mutation call, notifications |
| `hooks/useConvert*Form.ts` | Maps form values → API input types (dayjs → ISO, etc.) |
| `hooks/use*Columns.tsx` | Returns `TableColumnsType` — can be a hook to close over state |
| `interfaces/index.ts` | All TypeScript types scoped to this feature |
| `utils/*.ts` | Pure functions — no hooks, no side effects |

## Naming rules table

| File type | Convention | Example |
| --------- | ---------- | ------- |
| Component file | `PascalCase.tsx` | `EntityList.tsx` |
| Component folder | `PascalCase/` | `EntityList/` |
| Hook file | `camelCase.ts` | `useEntityList.ts` |
| Utility file | `kebab-case.ts` | `entity-helpers.ts` |
| Interface file | `index.ts` | `interfaces/index.ts` |
| Re-export | `index.ts` | `components/EntityList/index.ts` |

## index.ts re-export pattern

Every component folder must have an `index.ts` that re-exports the default component:

```ts
// {{CONTAINERS_PATH}}/Entities/components/EntityList/index.ts
export { default } from './EntityList';
```

This lets consumers import from the folder path:
```ts
import EntityList from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/components/EntityList';
```

## Where NOT to put things

| Code | Should NOT go in | Should go in |
| ---- | ---------------- | ------------ |
| Apollo query/mutation calls | `components/*.tsx` | `hooks/*.ts` |
| Business logic | `{{PAGES_PATH}}/*.tsx` | `{{CONTAINERS_PATH}}/*/hooks/*.ts` |
| Shared components | `{{CONTAINERS_PATH}}/*/components/` | `{{SHARED_PATH}}/components/` |
| Cross-feature helpers | `{{CONTAINERS_PATH}}/*/utils/` | `{{SHARED_PATH}}/utils/` |
