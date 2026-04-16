---
applyTo: '**/*.tsx,**/*.ts'
---

# Apollo GraphQL Conventions

## Rules

- **Only** use generated Apollo hooks from `{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}`.
- **Never** use raw `fetch`, `axios`, or `useQuery`/`useMutation` directly — always go through generated hooks.
- **Never** manually edit `{{GQL_GENERATED_PATH}}`.
- Define new operations in `{{GQL_QUERIES_PATH}}/` or `{{GQL_MUTATIONS_PATH}}/`, then run `{{CODEGEN_COMMAND}}`.

## Query Hook Pattern

Wrap generated hooks in a feature hook that returns a strongly typed interface:

```ts
// {{CONTAINERS_PATH}}/Entities/hooks/useEntity.ts
import type { ApolloError } from '@apollo/client';
import { useGetEntityQuery } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
import type { Entity } from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/interfaces';

interface UseEntityReturn {
  entity: Entity | undefined;
  loading: boolean;
  error: ApolloError | undefined;
  refetch: () => void;
}

const useEntity = (id: string): UseEntityReturn => {
  const { data, loading, error, refetch } = useGetEntityQuery({
    variables: { id },
    skip: !id,
  });

  return {
    entity: data?.getEntity as Entity | undefined,
    loading,
    error,
    refetch,
  };
};

export default useEntity;
```

## Mutation Hook Pattern

```ts
import {
  EntitiesDocument,
  useCreateEntityMutation,
} from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
import { {{NOTIFICATION_UTIL}} } from '{{NOTIFICATION_IMPORT}}';

const [createEntityMutation, { loading: isSubmitting }] =
  useCreateEntityMutation({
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

## Cache & Refetch

- Use `refetchQueries: [XxxDocument]` to refresh related list queries after mutations.
- Use `fetchPolicy: 'no-cache'` for list queries that must always reflect server state.
- Never store Apollo query results in Zustand — the Apollo cache is the source of truth.

## Codegen Workflow

```bash
# After editing any .gql file
{{CODEGEN_COMMAND}}

# Verify no TypeScript errors
{{CHECK_TYPES_CMD}}
```

## Rules

| Rule | Detail |
| ---- | ------ |
| ❌ Never edit generated file | `{{GQL_GENERATED_PATH}}` is auto-generated |
| ❌ Never use raw fetch/axios | All API calls go through generated Apollo hooks |
| ❌ Never call hooks in components | Place Apollo hooks inside `{{CONTAINERS_PATH}}/*/hooks/` |
| ✅ Always run codegen after .gql change | Types become stale without it |
| ✅ Always notify on mutation | Use `{{NOTIFICATION_UTIL}}` for success and error |
| ✅ Always refetch related lists | Use `refetchQueries: [XxxDocument]` after mutations |
