---
applyTo: '**'
---

# Naming Conventions

## General Rules

| Entity | Convention | Example |
| ------ | ---------- | ------- |
| Component files / folders | `PascalCase` | `PatientCard.tsx` |
| Non-component files / folders | `kebab-case` | `use-patient.ts` |
| Local variables | `camelCase` | `const patientList` |
| Constants | `SCREAMING_SNAKE_CASE` | `const MAX_PAGE_SIZE = 20` |
| Interfaces / Types | PascalCase, no `I` prefix | `interface PatientCardProps` |
| Custom hooks | `camelCase` prefixed with `use` | `usePatientList` |
| Event handlers | `handle` prefix | `handleSubmit`, `handleSelect` |
| Boolean props / variables | `is` / `has` / `can` prefix | `isLoading`, `hasError` |
| Context consumer hooks | `use` + context name | `usePatientContext` |
| Zustand store hooks | `use` + store name + `Store` | `useUIStore` |

## Event Handlers

Always prefix event handler functions with `handle`:

```tsx
// ✅
const handleSubmit = (e: React.FormEvent) => { ... };
const handleSelect = (id: string) => { ... };
const handleModalClose = () => { ... };

// ❌
const submit = () => { ... };
const onClickItem = () => { ... };
```

When forwarding handlers as props, name the prop with `on` prefix:

```tsx
interface CardProps {
  onSelect: (id: string) => void;
  onDelete?: (id: string) => void;
}

<Card onSelect={handleSelect} />
```

## Boolean Naming

| Prefix | Use for | Examples |
| ------ | ------- | -------- |
| `is` | State, status, identity | `isLoading`, `isOpen`, `isActive` |
| `has` | Presence of a value or feature | `hasError`, `hasPermission` |
| `can` | Capability or permission | `canEdit`, `canDelete` |
| `show` | Visibility toggle (UI-only) | `showModal`, `showTooltip` |

```tsx
// ✅
const [isSubmitting, setIsSubmitting] = useState(false);
const hasUnreadNotifications = notifications.some(n => !n.read);

// ❌ Ambiguous
const [loading, setLoading] = useState(false);
const unread = notifications.some(n => !n.read);
```

## File Naming

- Component files and their parent folders use the same `PascalCase` name:
  ```
  {{CONTAINERS_PATH}}/Patients/components/PatientCard/PatientCard.tsx
  {{CONTAINERS_PATH}}/Patients/components/PatientCard/index.ts   ← re-export
  ```
- Hook files use `camelCase`:
  ```
  {{CONTAINERS_PATH}}/Patients/hooks/usePatientList.ts
  {{SHARED_PATH}}/hooks/useDebounce.ts
  ```
- Utility / helper files use `kebab-case`:
  ```
  {{SHARED_PATH}}/utils/format-date.ts
  {{CONTAINERS_PATH}}/Patients/utils/patient-helpers.ts
  ```
- Test files mirror the source file name with `.test`:
  ```
  tests/unit/PatientCard.test.tsx
  tests/unit/usePatientList.test.ts
  ```
