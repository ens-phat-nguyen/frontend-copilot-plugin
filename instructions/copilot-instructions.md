# {{PROJECT_NAME}} — GitHub Copilot Instructions

## Project Overview

{{PROJECT_NAME}} is a **frontend web application** built with React 18 + TypeScript,
Vite, and {{UI_LIBRARY}}.

---

## Detailed Instructions

Granular rules are split into focused files under `.github/instructions/`. Copilot
automatically applies the relevant file based on the `applyTo` glob in each file's
frontmatter.

| File                                 | Covers                                                                  |
| ------------------------------------ | ----------------------------------------------------------------------- |
| `react.instructions.md`              | Component definition, hooks, context, composition, performance          |
| `typescript.instructions.md`         | Strict mode, interfaces vs types, generics, discriminated unions, enums |
| `naming-conventions.instructions.md` | Naming table, event handlers, boolean prefixes                          |
| `imports.instructions.md`            | Path aliases, import order, type-only imports                           |
| `apollo-graphql.instructions.md`     | Generated hook patterns, query, mutation, cache                         |
| `zustand.instructions.md`            | Slice pattern, selector best practice, rules                            |
| `routing.instructions.md`            | Thin page wrapper, params, protected routes, navigation                 |
| `styling.instructions.md`            | {{UI_LIBRARY}}, {{CSS_APPROACH}}, conditional classes                   |
| `dos-and-donts.instructions.md`      | Quick-reference do's and don'ts across all topics                       |

---

## Tech Stack

| Concern       | Library / Tool                                            |
| ------------- | --------------------------------------------------------- |
| Framework     | React 18 + TypeScript (strict)                            |
| Build         | Vite + SWC                                                |
| UI Library    | {{UI_LIBRARY}}                                            |
| Styling       | {{CSS_APPROACH}}                                          |
| State         | Zustand (client) + Apollo Client in-memory cache (server) |
| Data fetching | Apollo Client v3 — generated typed hooks only             |
| Routing       | {{ROUTING_LIB}}                                           |
| i18n          | react-i18next                                             |
| Testing       | Vitest + @testing-library/react + happy-dom               |

---

## Folder Structure

```
src/
  {{CONTAINERS_PATH}}/   # Feature modules (colocated by domain)
    <Feature>/
      components/        # Presentational UI
      hooks/             # Custom hooks
      interfaces/        # TypeScript types for this feature
      utils/             # Helper functions
  graphql/
    fragments/
    queries/
    mutations/
    generated/           # AUTO-GENERATED — never edit manually
  locales/               # i18n translation files
  {{PAGES_PATH}}/        # Route-level entry points (thin wrappers)
  routers/               # Route definitions and guards
  {{SHARED_PATH}}/       # Cross-cutting reusables
    components/
    hooks/
    layouts/
    utils/
  {{STORES_PATH}}/       # Zustand slices
```

**Rule:** Feature-specific code lives in `{{CONTAINERS_PATH}}/`. Shared cross-feature
code goes in `{{SHARED_PATH}}/`. Pages are thin route entry points only.
