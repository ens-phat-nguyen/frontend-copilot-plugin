# Codegen Configuration Reference

## How codegen works

Running `{{CODEGEN_COMMAND}}` reads your `.gql` files, queries the GraphQL schema,
and writes typed TypeScript to `{{GQL_GENERATED_PATH}}`. This file is the **only**
source of all Apollo hooks and types in the project.

**Never edit it manually** — it is overwritten on every codegen run.

## Config file: `codegen.ts` (root)

Key sections:

| Section | Purpose |
| ------- | ------- |
| `schema` | GraphQL API endpoint or local schema file |
| `documents` | Glob for `.gql` files to process (queries, mutations, fragments) |
| `generates` | Output path (`{{GQL_GENERATED_PATH}}`) and plugins |

## Generated output structure

After codegen, `{{GQL_GENERATED_PATH}}` exports:

| Export pattern | Example | Use |
| -------------- | ------- | --- |
| `useXxxQuery` | `useEntitiesQuery` | Fetch data, reactive |
| `useXxxLazyQuery` | `useEntitiesLazyQuery` | Fetch on-demand |
| `useXxxMutation` | `useCreateEntityMutation` | Write data |
| `XxxDocument` | `EntitiesDocument` | Pass to `refetchQueries` |
| `XxxQuery` type | `EntitiesQuery` | TypeScript type for response |
| `XxxInput` type | `CreateEntityInput` | TypeScript type for mutation input |
| `XxxFilterInput` | `EntityFilterInput` | TypeScript type for filter |
| `XxxSortInput` | `EntitySortInput` | TypeScript type for sort |

## File locations

```
{{GQL_QUERIES_PATH}}/        ← Write query .gql files here
{{GQL_MUTATIONS_PATH}}/      ← Write mutation .gql files here
{{GQL_FRAGMENTS_PATH}}/      ← Write fragment .gql files here
{{GQL_GENERATED_PATH}}       ← Auto-generated — never edit
```

## Naming convention

| Operation name in .gql | Generated hook | Generated document |
| ---------------------- | -------------- | ------------------ |
| `query Entities(...)` | `useEntitiesQuery` | `EntitiesDocument` |
| `query GetEntity(...)` | `useGetEntityQuery` | `GetEntityDocument` |
| `mutation CreateEntity(...)` | `useCreateEntityMutation` | `CreateEntityDocument` |
| `fragment EntityFields on Entity` | Spread with `...EntityFields` | — |

## Workflow after schema changes

When the backend adds/removes fields on an entity:

1. Update your `.gql` files to add/remove the fields
2. Run `{{CODEGEN_COMMAND}}`
3. Fix any TypeScript errors caused by shape changes
4. Run `{{CHECK_TYPES_CMD}}` — must pass with zero errors
