---
name: create-graphql-operation
description: >
  Use when adding a new GraphQL query, mutation, or fragment to the codebase.
  Triggers on: "add query", "add mutation", "fetch data from API", "call API",
  "define GraphQL operation", "need to query X", "need to mutate X", "add
  GraphQL for feature", "regenerate types", or any task that requires reading
  from or writing to the GraphQL API.
---

# create-graphql-operation

A step-by-step workflow for adding GraphQL operations. Every API call goes
through `.gql` files → `{{CODEGEN_COMMAND}}` → generated hooks. Never write
raw `fetch`/`axios` calls or hand-write Apollo hooks.

---

## When to Use

- Adding a new query to display data in a component or hook
- Adding a new mutation to create, update, or delete server data
- Adding a fragment to share field selections across operations
- After modifying an existing `.gql` file (field additions/removals)
- When TypeScript complains about missing generated types

---

## Required Workflow

**Follow steps in order. Do not skip.**

### Step 1 — Write the `.gql` file

- **Queries** → `{{GQL_QUERIES_PATH}}/<domain>.gql`
- **Mutations** → `{{GQL_MUTATIONS_PATH}}/<domain>.gql`
- **Fragments** → `{{GQL_FRAGMENTS_PATH}}/<domain>.gql`

Name operations in `PascalCase`. Operation name becomes the hook name.

```graphql
# {{GQL_QUERIES_PATH}}/entity.gql
query Entities($input: EntityQueryInput!) {
  entities(input: $input) {
    items {
      id
      createdAt
      name
      status
    }
    meta {
      page
      size
      totalItems
      totalPages
    }
  }
}
```

```graphql
# {{GQL_MUTATIONS_PATH}}/entity.gql
mutation CreateEntity($input: CreateEntityInput!) {
  createEntity(input: $input) {
    code
    success
  }
}
```

### Step 2 — Run codegen

```bash
{{CODEGEN_COMMAND}}
```

This regenerates `{{GQL_GENERATED_PATH}}`. After it runs, you'll have typed
hooks like `useEntitiesQuery`, `useEntitiesLazyQuery`, `useCreateEntityMutation`,
and document constants like `EntitiesDocument`.

**NEVER edit `{{GQL_GENERATED_PATH}}` manually.**

### Step 3 — Use the generated hook in a container hook

Import only from `{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}`. All hooks live in the
container's `hooks/` folder — never directly in a component.

```ts
// {{CONTAINERS_PATH}}/Entities/hooks/useGetEntityList.ts
import {
  EntitiesDocument,
  useCreateEntityMutation,
  useEntitiesQuery,
} from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
```

For query hooks, prefer `{{TABLE_CONTROL_HOOK}}` when the result is a
paginated list (see the `build-table-list` skill). Use `useQuery` / `useLazyQuery`
directly only for non-table data.

### Step 4 — Handle mutation response

Always provide `onCompleted` + `refetchQueries`:

```ts
const [createEntityMutation, { loading }] = useCreateEntityMutation({
  onCompleted(data) {
    if (data.createEntity.success) {
      {{NOTIFICATION_UTIL}}({ message: 'Entity created', type: 'success' });
      form.resetFields();
    }
  },
  onError() {
    {{NOTIFICATION_UTIL}}({ message: 'Failed to create entity', type: 'error' });
  },
  refetchQueries: [EntitiesDocument],
});
```

### Step 5 — Verify types

```bash
{{CHECK_TYPES_CMD}}
```

No TypeScript errors should remain after codegen.

---

## Checklists

### Adding a query

```
- [ ] Write query in {{GQL_QUERIES_PATH}}/<domain>.gql
- [ ] Run {{CODEGEN_COMMAND}}
- [ ] Import generated hook (useXxxQuery / useXxxLazyQuery) from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}'
- [ ] Import generated document (XxxDocument) for refetchQueries if needed
- [ ] Run {{CHECK_TYPES_CMD}} — no errors
```

### Adding a mutation

```
- [ ] Write mutation in {{GQL_MUTATIONS_PATH}}/<domain>.gql
- [ ] Run {{CODEGEN_COMMAND}}
- [ ] Import generated hook (useXxxMutation) from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}'
- [ ] Provide onCompleted with {{NOTIFICATION_UTIL}} success call
- [ ] Provide onError with {{NOTIFICATION_UTIL}} error call
- [ ] Provide refetchQueries: [XxxDocument] to refresh affected lists
- [ ] Expose { loading } from mutation tuple for button disabled state
- [ ] Run {{CHECK_TYPES_CMD}} — no errors
```

### Adding a fragment

```
- [ ] Write fragment in {{GQL_FRAGMENTS_PATH}}/<domain>.gql
- [ ] Spread fragment in relevant query/mutation with ...FragmentName
- [ ] Run {{CODEGEN_COMMAND}}
- [ ] Run {{CHECK_TYPES_CMD}} — no errors
```

---

## Rules

| Rule | Detail |
| ---- | ------ |
| ❌ Never edit generated file | `{{GQL_GENERATED_PATH}}` is auto-generated — any manual edits are wiped on next codegen |
| ❌ Never use raw fetch/axios | All API calls go through generated Apollo hooks |
| ❌ Never call hooks in components | Place Apollo hooks inside `{{CONTAINERS_PATH}}/*/hooks/` |
| ✅ Always run codegen after .gql change | Types become stale without it |
| ✅ Always notify on mutation | Use `{{NOTIFICATION_UTIL}}` from `{{NOTIFICATION_IMPORT}}` |
| ✅ Always refetch related lists | Use `refetchQueries: [XxxDocument]` after mutations |

---

## References

- [codegen-config.md](references/codegen-config.md) — Codegen config breakdown, generated output structure
- [apollo-patterns.md](references/apollo-patterns.md) — refetchQueries, lazy queries, fragments, error handling

## Live Docs (Context7 — enable when MCP available)

```
resolve-library-id("apollo client")         → /apollographql/apollo-client
get-library-docs("/apollographql/apollo-client", topic="useMutation")
get-library-docs("/apollographql/apollo-client", topic="useQuery")
```
