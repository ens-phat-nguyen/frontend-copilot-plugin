# Mock Setup Reference

## Apollo MockedProvider

Wrap components that use Apollo hooks with `MockedProvider`:

```tsx
import { MockedProvider } from '@apollo/client/testing';
import { EntitiesDocument } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

const mocks = [
  {
    request: {
      query: EntitiesDocument,
      variables: {
        input: { paginate: { page: 1, size: 20 }, sort: [], filter: {} },
      },
    },
    result: {
      data: {
        entities: {
          items: [
            { id: '1', name: 'Test Entity', status: 'ACTIVE', createdAt: '2024-01-01' },
          ],
          meta: { page: 1, size: 20, totalItems: 1, totalPages: 1 },
        },
      },
    },
  },
];

// In test:
render(
  <MockedProvider mocks={mocks} addTypename={false}>
    <EntityList />
  </MockedProvider>
);
```

**Important:** `variables` must exactly match what the component passes to
the query. If they don't match, `MockedProvider` returns no data and the test hangs.

## Mutation mock

```tsx
const createMock = {
  request: {
    query: CreateEntityDocument,
    variables: { input: { name: 'New Entity', status: 'ACTIVE' } },
  },
  result: {
    data: { createEntity: { code: 200, success: true } },
  },
};
```

## i18n mock

The `tests/__mocks__/i18n.cjs` mock makes `t('key')` return the key as-is.
It is automatically applied via the `moduleNameMapper` in `vitest.config.ts`.

If you need to assert on translation keys:

```tsx
// ✅ Assert on the key (mocked t() returns the key)
expect(screen.getByText('entities.columns.name')).toBeInTheDocument();
```

To manually mock `useTranslation` in a specific test:

```ts
vi.mock('react-i18next', () => ({
  useTranslation: () => ({ t: (key: string) => key }),
}));
```

## SVG mock

`tests/__mocks__/svg.cjs` replaces SVG imports with a stub component.
No setup needed — it's auto-applied via vitest config.

## Router mock

Wrap components that use `useNavigate` or `Link`:

```tsx
import { MemoryRouter } from 'react-router-dom';

render(
  <MemoryRouter initialEntries={['/entities']}>
    <EntityList />
  </MemoryRouter>
);
```

For testing navigation effects:

```tsx
import { createMemoryHistory } from 'history';
import { Router } from 'react-router-dom';

const history = createMemoryHistory();
render(
  <Router location={history.location} navigator={history}>
    <EntityDetail />
  </Router>
);

// Assert navigation happened
expect(history.location.pathname).toBe('/entities');
```

## Reusable wrapper factory

Define a `createWrapper` helper in your test file to avoid repetition:

```tsx
import type { ReactNode } from 'react';
import { MockedProvider } from '@apollo/client/testing';
import { MemoryRouter } from 'react-router-dom';

const createWrapper = (mocks: any[] = []) => {
  const Wrapper = ({ children }: { children: ReactNode }) => (
    <MockedProvider mocks={mocks} addTypename={false}>
      <MemoryRouter>{children}</MemoryRouter>
    </MockedProvider>
  );
  return Wrapper;
};

// Usage
const wrapper = createWrapper(mocks);
render(<EntityList />, { wrapper });
// or
renderHook(() => useEntityList(), { wrapper });
```
