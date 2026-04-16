# frontend-copilot-plugin

A portable GitHub Copilot plugin for frontend teams. Encapsulates instructions,
agent skills, prompt commands, and MCP config into a single installable package.

---

## What's in the box

```
frontend-copilot-plugin/
├── plugin.config.json          ← manifest: placeholder keys and detection rules
├── instructions/               ← generic instruction templates (project-agnostic)
├── skills/                     ← 6 agent skills with reference docs
├── prompts/                    ← Copilot slash commands
└── mcp.json                    ← MCP server config template
```

---

## How to install into a project

### Option 1 — AI-assisted init (recommended)

1. Copy this `frontend-copilot-plugin/` folder into your target project (anywhere — e.g., `tools/`, `vendor/`, project root).
2. Open GitHub Copilot Chat (agent mode).
3. Type `/init-fe-plugin` and press Enter.

The AI will automatically locate the plugin folder, scan your `package.json`, `tsconfig.json`, `vite.config.ts`, and
`src/` folder structure, then automatically:

- Detect which libraries you use (Apollo, Zustand, Ant Design, Tailwind, etc.)
- Fill in all `{{PLACEHOLDER}}` tokens with your real project values
- Copy adapted instructions → `.github/instructions/`
- Copy adapted skills → `.github/skills/`
- Copy prompts → `.github/prompts/`
- Generate `.github/copilot-instructions.md`
- Copy `mcp.json` → `.vscode/mcp.json`

### Option 2 — Manual install

1. Copy `instructions/*.instructions.md` → `.github/instructions/`
2. Copy `skills/` → `.github/skills/`
3. Copy `prompts/` → `.github/prompts/`
4. Copy `mcp.json` → `.vscode/mcp.json`
5. Find-and-replace all `{{PLACEHOLDER}}` tokens (see `plugin.config.json` for the full list)

---

## Included skills

| Skill                      | Trigger phrases                                                       |
| -------------------------- | --------------------------------------------------------------------- |
| `create-graphql-operation` | "add query", "add mutation", "fetch data from API"                    |
| `scaffold-feature`         | "add feature", "new module", "new page", "scaffold X"                 |
| `build-table-list`         | "paginated table", "list view", "table with filters"                  |
| `build-form`               | "create form", "edit form", "form with mutation"                      |
| `write-tests`              | "write tests", "test this component", "unit test"                     |
| `design-components`        | "how do I design this component", "should I use props or composition" |

---

## Included prompt commands

| Command                 | Description                                                     |
| ----------------------- | --------------------------------------------------------------- |
| `/init-fe-plugin`       | Scan codebase and install this plugin (adapted to your project) |
| `/scaffold-feature`     | Scaffold a complete new feature end-to-end                      |
| `/create-gql-operation` | Add a new GraphQL query or mutation                             |
| `/write-tests`          | Write Vitest + RTL tests for a component or hook                |
| `/code-review`          | Review code against all project conventions                     |

---

## Placeholder reference

All `{{PLACEHOLDER}}` tokens used across instructions and skills are documented
in `plugin.config.json`. The `/init-fe-plugin` command fills these automatically.

---

## Updating the plugin

After running `/init-fe-plugin`, the installed files in `.github/` are your
project-specific versions. Future plugin updates require re-running `/init-fe-plugin`
(it will overwrite `.github/instructions/`, `.github/skills/`, `.github/prompts/`).

---

## How it works (under the hood)

The `/init-fe-plugin` prompt is a Copilot agent prompt (`.github/prompts/*.prompt.md`).
When triggered via `/init-fe-plugin` in Copilot Chat (agent mode), it instructs the
AI to:

1. Read project files to detect configuration
2. Build a `{{KEY}} → value` replacement map
3. Copy + fill each template file to the correct `.github/` destination
4. Report what was installed and what was skipped (optional modules)
