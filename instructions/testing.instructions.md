---
applyTo: '**/*.tsx,**/*.ts'
---

# Testing Conventions

## Setup

Tests use **Vitest** + **@testing-library/react** + **happy-dom**.
Focus on user-observable behavior — not implementation details.

## File Locations

```
tests/
├── unit/           ← Unit tests for components, hooks, utils
├── integrations/   ← Integration tests
├── setup.ts        ← Global test setup
└── __mocks__/
    ├── i18n.cjs    ← Mocks react-i18next (t() returns key as-is)
    ├── svg.cjs     ← Mocks SVG imports
    └── file.cjs    ← Mocks file imports
```

Test files mirror source file names with `.test`:
- `tests/unit/EntityList.test.tsx` → for `{{CONTAINERS_PATH}}/Entities/components/EntityList/`
- `tests/unit/useEntityList.test.ts` → for `{{CONTAINERS_PATH}}/Entities/hooks/useEntityList.ts`

## Running Tests

```bash
{{TEST_COMMAND}}
```

## Component Test Pattern

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MockedProvider } from '@apollo/client/testing';
import { MemoryRouter } from 'react-router-dom';
import EntityList from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/components/EntityList';
import { EntitiesDocument } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

const mocks = [{
  request: {
    query: EntitiesDocument,
    variables: { input: { paginate: { page: 1, size: 20 } } },
  },
  result: {
    data: {
      entities: {
        items: [{ id: '1', name: 'Item One' }],
        meta: { page: 1, size: 20, totalItems: 1, totalPages: 1 },
      },
    },
  },
}];

describe('EntityList', () => {
  it('renders entity rows from query', async () => {
    render(
      <MockedProvider mocks={mocks} addTypename={false}>
        <MemoryRouter>
          <EntityList />
        </MemoryRouter>
      </MockedProvider>,
    );
    expect(await screen.findByText('Item One')).toBeInTheDocument();
  });
});
```

## Hook Test Pattern

```ts
import { renderHook, waitFor } from '@testing-library/react';
import { MockedProvider } from '@apollo/client/testing';
import useEntityList from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/hooks/useEntityList';

const wrapper = ({ children }: { children: React.ReactNode }) => (
  <MockedProvider mocks={[...]} addTypename={false}>{children}</MockedProvider>
);

describe('useEntityList', () => {
  it('returns loading true initially', () => {
    const { result } = renderHook(() => useEntityList(), { wrapper });
    expect(result.current.loading).toBe(true);
  });

  it('returns data after query resolves', async () => {
    const { result } = renderHook(() => useEntityList(), { wrapper });
    await waitFor(() => {
      expect(result.current.items).toHaveLength(1);
    });
  });
});
```

## Rules

| Rule | Detail |
| ---- | ------ |
| ✅ Query by role first | `getByRole`, `getByLabelText`, `getByText` |
| ✅ Use `userEvent` | Not `fireEvent` — closer to real browser behavior |
| ✅ Use `findBy*` for async | Don't use `getBy*` before data loads |
| ❌ No testing internal state | Test what users see, not implementation |
| ❌ No `getByTestId` as first choice | Use accessible queries instead |
