# Hook Test Patterns Reference

## renderHook with wrapper

Use `renderHook` from `@testing-library/react` to test custom hooks.
Provide required context (Apollo, Router) via the `wrapper` option:

```ts
import { renderHook, waitFor } from '@testing-library/react';
import { MockedProvider } from '@apollo/client/testing';
import useEntityList from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/hooks/useEntityList';
import { EntitiesDocument } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

const listMock = {
  request: {
    query: EntitiesDocument,
    variables: { input: { paginate: { page: 1, size: 20 }, sort: [], filter: {} } },
  },
  result: {
    data: {
      entities: {
        items: [{ id: '1', name: 'Test Entity', status: 'ACTIVE' }],
        meta: { page: 1, size: 20, totalItems: 1, totalPages: 1 },
      },
    },
  },
};

const wrapper = ({ children }: { children: React.ReactNode }) => (
  <MockedProvider mocks={[listMock]} addTypename={false}>
    {children}
  </MockedProvider>
);
```

## Testing initial loading state

```ts
it('returns loading true initially', () => {
  const { result } = renderHook(() => useEntityList(), { wrapper });
  expect(result.current.tableProps.loading).toBe(true);
});
```

## Testing resolved data

Use `waitFor` to wait for the query to resolve:

```ts
it('returns entity data after query resolves', async () => {
  const { result } = renderHook(() => useEntityList(), { wrapper });

  await waitFor(() => {
    expect(result.current.tableProps.loading).toBe(false);
  });

  expect(result.current.tableProps.dataSource).toHaveLength(1);
  expect(result.current.tableProps.dataSource[0].name).toBe('Test Entity');
});
```

## Testing mutations with act

Wrap state updates triggered by mutations in `act`:

```ts
import { act } from '@testing-library/react';

it('calls mutation on submit', async () => {
  const { result } = renderHook(() => useEntityForm(), { wrapper });

  await act(async () => {
    result.current.handleSubmit({ name: 'New Entity', status: 'ACTIVE' });
  });

  await waitFor(() => {
    expect(result.current.isSubmitting).toBe(false);
  });
});
```

## Testing error state

```ts
const errorWrapper = ({ children }: { children: React.ReactNode }) => (
  <MockedProvider
    mocks={[{
      request: { query: EntitiesDocument, variables: {...} },
      error: new Error('Network error'),
    }]}
    addTypename={false}
  >
    {children}
  </MockedProvider>
);

it('exposes error when query fails', async () => {
  const { result } = renderHook(() => useEntityList(), { wrapper: errorWrapper });

  await waitFor(() => {
    expect(result.current.error).toBeDefined();
  });
});
```

## Testing pure state hooks (no Apollo)

For hooks that only use `useState` / `useReducer`:

```ts
import { renderHook, act } from '@testing-library/react';
import useCounter from '{{PATH_ALIAS}}{{SHARED_PATH}}/hooks/useCounter';

it('increments count', () => {
  const { result } = renderHook(() => useCounter(0));

  act(() => {
    result.current.increment();
  });

  expect(result.current.count).toBe(1);
});
```

## Cleanup

`@testing-library/react` handles cleanup automatically after each test via
`afterEach`. You only need manual cleanup when testing subscriptions or
timers:

```ts
it('cleans up timer on unmount', () => {
  vi.useFakeTimers();
  const { unmount } = renderHook(() => usePolling());

  unmount();
  vi.advanceTimersByTime(5000);

  // Assert no state updates happened after unmount
  vi.useRealTimers();
});
```
