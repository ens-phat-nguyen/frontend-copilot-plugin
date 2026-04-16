---
applyTo: '**'
---

# Do's and Don'ts

## Do

### React

- Use arrow function components — `const Foo = (props: FooProps) => { ... }`.
- Default-export components; named-export hooks and utilities.
- Return objects (not arrays) from custom hooks.
- Use `React.memo` on pure presentational components with stable props.
- Use `useCallback` for handlers passed to memoised children.
- Use `useMemo` for expensive derived values.
- Provide cleanup functions in `useEffect` when using subscriptions or timers.

### TypeScript

- Type all props, hook return values, and function parameters explicitly.
- Use `unknown` + type narrowing instead of `any`.
- Use `interface` for object shapes; `type` for unions and utility aliases.
- Use `const` object + `typeof` for enums.
- Use discriminated unions to model mutually exclusive states.

### Code Organisation

- Colocate feature code inside `{{CONTAINERS_PATH}}/<Feature>/` sub-folders.
- Keep `{{PAGES_PATH}}/` thin — move all logic to `{{CONTAINERS_PATH}}/` hooks and components.
- Use `{{PATH_ALIAS}}` path aliases for all cross-module imports.
- Put shared cross-feature code in `{{SHARED_PATH}}/`.

### UI & Styling

- Use {{UI_LIBRARY}} components as the primary UI building blocks.
- Use {{CSS_APPROACH}} utility classes for layout, spacing, and typography.
- Use `clsx` for conditional class names.
- Use `dayjs` for all date operations.
- Use `lodash-es` for utility operations (tree-shakeable).

### Data

- Use only generated Apollo hooks for all API calls.
- Define new queries/mutations in `{{GQL_QUERIES_PATH}}/` or `{{GQL_MUTATIONS_PATH}}/` and run `{{CODEGEN_COMMAND}}`.
- Keep server data in the Apollo cache — never duplicate into Zustand.
- Select only the Zustand state slices you need to avoid unnecessary re-renders.

### i18n

- Add every user-visible string to `{{LOCALES_PATH}}` and access via `t()`.

### Git

- Follow Conventional Commits (`feat:`, `fix:`, `refactor:`, etc.).
- Write tests for new components and hooks.

---

## Don't

### React

- ❌ Use `React.FC<>` for component definitions.
- ❌ Call hooks inside conditionals, loops, or nested functions.
- ❌ Use `useEffect` to sync one piece of state from another — derive with `useMemo` instead.
- ❌ Use `useEffect` for data fetching — use Apollo hooks.
- ❌ Pass new object/array literals as props every render without memoisation.

### TypeScript

- ❌ Prefix interface names with `I` (`IPatient`, `IProps`).
- ❌ Use `any` — use `unknown` with narrowing.
- ❌ Use non-null assertions (`!`) unless you can guarantee non-null.
- ❌ Cast types with `as` unless absolutely necessary (e.g., after `as const`).
- ❌ Use TypeScript `enum` — use `const` objects instead.

### Code Organisation

- ❌ Put business logic inside page components in `{{PAGES_PATH}}/`.
- ❌ Use relative `../../../` paths for cross-module imports — use `{{PATH_ALIAS}}` aliases.
- ❌ Store server/remote data in Zustand.
- ❌ Use `React.useState` for state shared across multiple unrelated components.

### Data

- ❌ Use raw `fetch` or `axios` for API calls.
- ❌ Manually edit `{{GQL_GENERATED_PATH}}`.
- ❌ Select the entire Zustand store object — always select a specific slice.

### Styling

- ❌ Use inline `style={{}}` when a utility class exists.
- ❌ Hard-code hex/rgb colour values in JSX.
- ❌ Use `moment.js` — use `dayjs`.

### i18n

- ❌ Hardcode strings directly in JSX.

### Git

- ❌ Commit `console.log` statements.
- ❌ Commit commented-out code.
- ❌ Use non-conventional commit messages.
