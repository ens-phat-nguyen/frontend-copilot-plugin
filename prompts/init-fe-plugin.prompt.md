---
name: init-fe-plugin
description: >
  Scan this project's codebase and install the frontend-copilot-plugin — adapting
  all instructions, skills, and prompts to match this project's specific folder
  structure, libraries, and commands.
---

# /init-fe-plugin

You are installing **frontend-copilot-plugin** into this project. Follow every
step below exactly and in order.

---

## Step 0 — Locate the plugin source folder

Before anything else, find where the plugin source files live in this project.

Use `file_search` to locate `plugin.config.json`. The folder that contains it is
the **plugin root** (e.g., `tools/frontend-copilot-plugin`, `vendor/frontend-copilot-plugin`).

Store this path as `PLUGIN_ROOT` and use it as the base for all source file reads
in the steps below (replacing every `<PLUGIN_ROOT>` reference).

---

## Step 1 — Detect project configuration

Read the following files to build a replacement map:

1. **`package.json`** — detect: project name, installed libraries, npm scripts
2. **`tsconfig.json`** — detect: path alias configuration (`compilerOptions.paths`)
3. **`vite.config.ts`** (or `vite.config.js`) — detect: `resolve.alias` entries
4. **`src/` folder structure** — use `list_dir` to find: containers, pages, stores, graphql, shared paths

### Build this replacement map

| Placeholder               | How to detect                                                                               | Fallback                         |
| ------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------- |
| `{{PROJECT_NAME}}`        | `package.json` → `name` field, title-cased                                                  | `My Project`                     |
| `{{PATH_ALIAS}}`          | First key in `tsconfig.paths` (e.g. `#/`) or vite alias                                     | `#/`                             |
| `{{ALIAS_MAP}}`           | All `tsconfig.paths` entries as markdown table rows                                         | —                                |
| `{{CONTAINERS_PATH}}`     | Look for `src/containers/`, `src/features/`, `src/modules/`                                 | `src/containers`                 |
| `{{PAGES_PATH}}`          | Look for `src/pages/`, `src/views/`, `src/routes/`                                          | `src/pages`                      |
| `{{ROUTERS_FILE}}`        | Look for `src/routers/index.tsx`, `src/router.tsx`, `src/App.tsx`                           | `src/routers/index.tsx`          |
| `{{ROUTERS_DIR}}`         | Parent directory of `{{ROUTERS_FILE}}` (strip filename)                                     | `src/routers`                    |
| `{{SHARED_PATH}}`         | Look for `src/shared/`, `src/common/`, `src/utils/`                                         | `src/shared`                     |
| `{{STORES_PATH}}`         | Look for `src/stores/`, `src/store/`                                                        | `src/stores`                     |
| `{{GQL_QUERIES_PATH}}`    | Look for `src/graphql/queries/`, `src/queries/`                                             | `src/graphql/queries`            |
| `{{GQL_MUTATIONS_PATH}}`  | Look for `src/graphql/mutations/`, `src/mutations/`                                         | `src/graphql/mutations`          |
| `{{GQL_FRAGMENTS_PATH}}`  | Look for `src/graphql/fragments/`, `src/fragments/`                                         | `src/graphql/fragments`          |
| `{{GQL_GENERATED_PATH}}`  | Look for `src/graphql/generated/schemas`, `src/generated/`, `src/__generated__/`            | `src/graphql/generated/schemas`  |
| `{{LOCALES_PATH}}`        | Look for `src/locales/en.json`, `src/i18n/en.json`, `public/locales/en/translation.json`    | `src/locales/en.json`            |
| `{{LAYOUT_COMPONENT}}`    | Search for `PrivateLayout`, `MainLayout`, `AppLayout` in shared/layouts or layouts/         | `PrivateLayout`                  |
| `{{LAYOUT_IMPORT_PATH}}`  | Derive from `{{LAYOUT_COMPONENT}}` file location + `{{PATH_ALIAS}}`                         | `#/shared/layouts/PrivateLayout` |
| `{{TABLE_CONTROL_HOOK}}`  | Search for `useTableControl`, `useTable`, `usePaginatedQuery` in shared/hooks/              | `useTableControl`                |
| `{{TABLE_HOOK_IMPORT}}`   | Derive from `{{TABLE_CONTROL_HOOK}}` file location + `{{PATH_ALIAS}}`                       | `#/shared/hooks/useTables`       |
| `{{NOTIFICATION_UTIL}}`   | Search for `openNotification`, `showNotification`, `toast` in shared/utils/                 | `openNotification`               |
| `{{NOTIFICATION_IMPORT}}` | Derive from `{{NOTIFICATION_UTIL}}` file location + `{{PATH_ALIAS}}`                        | `#/shared/utils/notification`    |
| `{{UI_LIBRARY}}`          | `antd` → `Ant Design v5`, `@mui/material` → `Material UI`, `@chakra-ui/react` → `Chakra UI` | `Ant Design v5`                  |
| `{{CSS_APPROACH}}`        | `tailwindcss` → `Tailwind CSS v3`, `styled-components` → `styled-components`                | `Tailwind CSS v3`                |
| `{{ROUTING_LIB}}`         | `react-router-dom` version in package.json                                                  | `React Router DOM v6`            |
| `{{CODEGEN_COMMAND}}`     | `package.json` scripts: look for `codegen`, `generate`, `gql:gen`                           | `pnpm codegen`                   |
| `{{CHECK_TYPES_CMD}}`     | `package.json` scripts: look for `check-types`, `typecheck`, `tsc --noEmit`                 | `pnpm check-types`               |
| `{{TEST_COMMAND}}`        | `package.json` scripts: look for `test:units`, `test:unit`, `test`, `vitest`                | `pnpm test:units`                |
| `{{I18N_SCAN_CMD}}`       | `package.json` scripts: look for `i18n:scan`, `i18n`, `extract-i18n`                        | `pnpm i18n:scan`                 |

---

## Step 2 — Determine which modules to install

Check `package.json` dependencies to decide which conditional modules to include:

| Condition                        | Install                                                                                                          |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Has `@apollo/client`             | `apollo-graphql.instructions.md`, `create-graphql-operation` skill, `build-table-list` skill, `build-form` skill |
| Has `zustand`                    | `zustand.instructions.md`                                                                                        |
| Has `react-i18next` or `i18next` | `i18n.instructions.md`                                                                                           |
| Has `vitest` or `jest`           | `testing.instructions.md`, `write-tests` skill                                                                   |

---

## Step 3 — Create target directories

Ensure these directories exist in the project (create if missing):

```
.github/instructions/
.github/skills/
.github/prompts/
.vscode/
```

---

## Step 4 — Install instruction files

For each instruction file in `<PLUGIN_ROOT>/instructions/`:

1. Read the source file content
2. Replace **all** `{{PLACEHOLDER}}` tokens using the replacement map from Step 1
3. Write the adapted content to `.github/instructions/<filename>`
4. Skip conditional modules not detected in Step 2

**Always install** (regardless of detected libraries):

- `copilot-instructions.md` → `.github/copilot-instructions.md` (not in `instructions/` subfolder)
- `react.instructions.md`
- `typescript.instructions.md`
- `naming-conventions.instructions.md`
- `imports.instructions.md`
- `dos-and-donts.instructions.md`
- `styling.instructions.md`
- `routing.instructions.md`

**Conditionally install** (based on Step 2):

- `apollo-graphql.instructions.md` (if Apollo detected)
- `zustand.instructions.md` (if Zustand detected)
- `i18n.instructions.md` (if i18next detected)
- `testing.instructions.md` (if vitest/jest detected)

---

## Step 5 — Install skill files

For each skill directory in `<PLUGIN_ROOT>/skills/`:

1. Copy the entire skill directory to `.github/skills/<skill-name>/`
2. In each copied file, replace **all** `{{PLACEHOLDER}}` tokens using the replacement map
3. Skip Apollo-dependent skills (`create-graphql-operation`, `build-table-list`, `build-form`)
   if Apollo was not detected in Step 2
4. Skip `write-tests` skill if no test framework was detected

**Always install**: `scaffold-feature`, `design-components`

---

## Step 6 — Install prompt files

Copy all files from `<PLUGIN_ROOT>/prompts/` to `.github/prompts/`,
applying the same placeholder replacement.

**Do NOT copy `init-fe-plugin.prompt.md` itself** (it's already installed — this file).

---

## Step 7 — Install MCP config

Copy `<PLUGIN_ROOT>/mcp.json` to `.vscode/mcp.json`.

If `.vscode/mcp.json` already exists, **ask the user** before overwriting.

---

## Step 8 — Print installation summary

After completing all steps, print a summary:

```
✅ frontend-copilot-plugin installed successfully

Project: {{PROJECT_NAME}}
Path alias: {{PATH_ALIAS}}

Instructions installed (N files):
  ✅ react.instructions.md
  ✅ typescript.instructions.md
  ... (list each)

Skills installed (N skills):
  ✅ scaffold-feature
  ✅ design-components
  ... (list each installed)
  ⏭  build-table-list (skipped — Apollo not detected)

Prompts installed:
  ✅ scaffold-feature.prompt.md
  ✅ create-gql-operation.prompt.md
  ...

MCP config: .vscode/mcp.json ✅

Next steps:
1. Review .github/copilot-instructions.md — verify project description is accurate
2. Reload VS Code for Copilot to pick up the new instructions
3. Test by typing /scaffold-feature in Copilot Chat
```

---

## Important notes

- If any placeholder could not be detected, use the fallback value and warn the user
- If a target file already exists, overwrite it (instructions and skills are idempotent)
- Preserve any existing `.github/prompts/` files that are NOT part of this plugin
- Do not modify any files outside of `.github/`, `.vscode/mcp.json`, and the source plugin folder
