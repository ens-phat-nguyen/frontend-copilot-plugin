# Apollo Patterns Reference

## refetchQueries

After a mutation that modifies list data, pass `refetchQueries` to automatically
re-fetch affected queries:

```ts
const [createEntity, { loading }] = useCreateEntityMutation({
  refetchQueries: [EntitiesDocument],  // re-runs all active Entities queries
});
```

You can also invalidate multiple queries:

```ts
refetchQueries: [EntitiesDocument, DashboardSummaryDocument],
```

## Lazy Queries

Use `useXxxLazyQuery` for on-demand fetching (triggered by user action, not on mount):

```ts
const [fetchEntity, { data, loading }] = useGetEntityLazyQuery();

const handleSelect = (id: string) => {
  fetchEntity({ variables: { id } });
};
```

## Fragments

Define fragments in `{{GQL_FRAGMENTS_PATH}}/` to share field selections:

```graphql
# {{GQL_FRAGMENTS_PATH}}/entity.gql
fragment EntityFields on Entity {
  id
  name
  status
  createdAt
}
```

Spread in queries:

```graphql
query Entities($input: EntityQueryInput!) {
  entities(input: $input) {
    items {
      ...EntityFields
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

After adding a fragment, run `{{CODEGEN_COMMAND}}`. The fragment becomes
`EntityFieldsFragmentDoc` in the generated file.

## Mutation tuple shape

`useXxxMutation` returns a tuple — always destructure with the name `loading`:

```ts
// ✅
const [createEntity, { loading: isSubmitting }] = useCreateEntityMutation({ ... });

// ❌ Avoid losing the rename
const result = useCreateEntityMutation({ ... });
```

## Error handling

Always provide both `onCompleted` and `onError`:

```ts
useCreateEntityMutation({
  onCompleted(data) {
    if (data.createEntity.success) {
      // happy path — notify, reset, close
    }
    // optionally handle success=false (server-side validation errors)
  },
  onError(error) {
    // network/GraphQL errors land here
    {{NOTIFICATION_UTIL}}({ message: error.message, type: 'error' });
  },
});
```

## fetchPolicy

| fetchPolicy | When to use |
| ----------- | ----------- |
| `cache-first` (default) | Detail views — cache hit is fine |
| `no-cache` | List views — must reflect server state after mutations |
| `network-only` | Always refetch but still write to cache |
| `cache-and-network` | Show stale data while refetching (UX optimisation) |

## Skip query

Use `skip` to prevent a query from running until required data is available:

```ts
const { data } = useGetEntityQuery({
  variables: { id },
  skip: !id,  // don't run if id is empty string / undefined
});
```
