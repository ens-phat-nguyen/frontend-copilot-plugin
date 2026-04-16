---
name: code-review
description: Review code against all project conventions — React, TypeScript, naming, imports, Apollo, Zustand, styling, and i18n.
---

# /code-review

You are reviewing code against all project conventions. Load these instruction files:

```
Read file: .github/instructions/react.instructions.md
Read file: .github/instructions/typescript.instructions.md
Read file: .github/instructions/naming-conventions.instructions.md
Read file: .github/instructions/imports.instructions.md
Read file: .github/instructions/dos-and-donts.instructions.md
```

Also load these if they exist:

- `.github/instructions/apollo-graphql.instructions.md`
- `.github/instructions/zustand.instructions.md`
- `.github/instructions/styling.instructions.md`

## Review checklist

For the provided code, check each category:

### React

- [ ] Arrow function components (no `React.FC<>`)
- [ ] No hooks inside conditions or loops
- [ ] `useEffect` only for side effects (not data fetching, not state sync)
- [ ] `React.memo` on pure presentational components
- [ ] `useCallback` for handlers passed to memoised children

### TypeScript

- [ ] All props, hook returns, and function params explicitly typed
- [ ] No `any` — `unknown` + narrowing instead
- [ ] `interface` for object shapes, `type` for unions
- [ ] No TypeScript `enum` — `const` objects instead
- [ ] No `I` prefix on interface names

### Naming

- [ ] Components: `PascalCase`
- [ ] Hooks: `camelCase` with `use` prefix
- [ ] Event handlers: `handle` prefix (not `on`)
- [ ] Boolean variables: `is` / `has` / `can` prefix
- [ ] Files: `PascalCase` for components, `kebab-case` for utils

### Imports

- [ ] `{{PATH_ALIAS}}` for all cross-module imports
- [ ] No relative `../../../` for cross-feature imports
- [ ] `import type` for pure type imports
- [ ] Correct import order (external → internal → relative)

### Apollo (if applicable)

- [ ] Only generated hooks used
- [ ] `refetchQueries` provided on mutations that affect lists
- [ ] `onCompleted` + `onError` on all mutations
- [ ] `openNotification` called for success and error

### Zustand (if applicable)

- [ ] Slice pattern in `{{STORES_PATH}}/`
- [ ] Minimum selector (no full store selection)
- [ ] No server data stored in Zustand

### Styling

- [ ] Tailwind classes preferred over inline styles
- [ ] `clsx` for conditional classes
- [ ] No hardcoded hex/rgb colours

### i18n

- [ ] No hardcoded strings in JSX — all through `t()`

## Output format

For each issue found:

- **Category** (e.g., React, TypeScript)
- **Severity**: ❌ Violation | ⚠️ Warning | 💡 Suggestion
- **File + line** (if provided)
- **Issue description**
- **Suggested fix** with code example
