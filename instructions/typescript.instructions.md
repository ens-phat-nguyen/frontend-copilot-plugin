---
applyTo: '**/*.tsx,**/*.ts'
---

# TypeScript Conventions

## Strict Mode

TypeScript is configured with `strict: true`, `noUnusedLocals`, and `noUnusedParameters`.
All code must compile without errors.

- Avoid `any` — use `unknown` with type narrowing instead.
- Avoid non-null assertions (`!`) unless the value is guaranteed non-null.
- Do not cast types unnecessarily with `as`.

## Types vs Interfaces

- Use `interface` for object shapes (component props, domain entities, API response shapes).
- Use `type` for unions, intersections, mapped types, and utility aliases.

```ts
// ✅ interface for object shapes
interface Patient {
  id: string;
  name: string;
  dateOfBirth: string;
}

// ✅ type for unions and computed aliases
type PatientStatus = 'active' | 'inactive' | 'pending';
type PatientWithStatus = Patient & { status: PatientStatus };
```

## Naming

- No `I` prefix on interfaces — `Patient`, not `IPatient`.
- PascalCase for all types and interfaces.

## Typing Component Props

Always define and name the props interface at the top of the file:

```tsx
interface CardProps {
  entityId: string;
  title: string;
  status: Status;
  onAction?: (id: string) => void;
}

const Card = ({ entityId, title, status, onAction }: CardProps) => {
  // ...
};
```

## Typing Hooks

Explicitly define and return a named interface for every custom hook:

```ts
interface UseEntityReturn {
  entity: Entity | undefined;
  loading: boolean;
  error: ApolloError | undefined;
  refetch: () => void;
}

const useEntity = (id: string): UseEntityReturn => {
  // ...
};
```

## Enums

Use `const` object + `typeof` instead of TypeScript `enum`:

```ts
// ✅
const Status = {
  Active: 'active',
  Inactive: 'inactive',
  Pending: 'pending',
} as const;

type Status = (typeof Status)[keyof typeof Status];

// ❌ Avoid TypeScript enum
enum Status { Active = 'active', Inactive = 'inactive' }
```

## Discriminated Unions

Use discriminated unions to model mutually exclusive states:

```ts
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };
```

## unknown + Type Narrowing

```ts
// ✅ Narrow unknown before using
function processValue(value: unknown) {
  if (typeof value === 'string') {
    return value.toUpperCase();
  }
  if (value instanceof Error) {
    return value.message;
  }
}
```

## Generics

Use descriptive generic parameter names in non-trivial cases:

```ts
// ✅ TData and TError are descriptive
function useAsyncState<TData, TError = Error>(
  fetcher: () => Promise<TData>
): AsyncState<TData, TError> { ... }
```
