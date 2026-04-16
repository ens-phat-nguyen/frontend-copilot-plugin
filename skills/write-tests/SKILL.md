---
name: write-tests
description: >
  Use when writing unit or integration tests for React components, custom
  hooks, or utility functions. Triggers on: "write tests", "add tests",
  "test this component", "test this hook", "unit test", "add coverage",
  "test the form", "test the list". Uses Vitest + React Testing Library +
  happy-dom. Covers component tests, hook tests, and mock setup for Apollo,
  i18n, and SVGs.
---

# write-tests

The testing setup uses Vitest + `@testing-library/react` + `happy-dom`.
Tests focus on user-observable behavior — not implementation details.

---

## When to Use

- Writing tests for a new component
- Writing tests for a new custom hook
- Writing tests for utility functions
- Adding coverage to existing untested code

---

## File Locations

```
tests/
├── unit/           ← Unit tests for components, hooks, utils
├── integrations/   ← Integration tests
├── setup.ts        ← Global test setup (beforeAll/afterAll)
└── __mocks__/
    ├── i18n.cjs    ← Mocks react-i18next (t() returns key as-is)
    ├── svg.cjs     ← Mocks SVG imports
    └── file.cjs    ← Mocks file imports
```

Test files mirror source file names with `.test`:
- `tests/unit/EntityList.test.tsx` for `{{CONTAINERS_PATH}}/Entities/components/EntityList/`
- `tests/unit/useEntityList.test.ts` for `{{CONTAINERS_PATH}}/Entities/hooks/useEntityList.ts`

---

## Required Workflow

### Step 1 — Set up mocks

Most tests need Apollo and i18n mocks. See [mock-setup.md](references/mock-setup.md).

### Step 2 — Write the test

Follow the structure: arrange → act → assert.
Query by accessible role/text, not by CSS class or test-id.

### Step 3 — Run and verify

```bash
{{TEST_COMMAND}}
```

---

## Component Test Structure

```tsx
// tests/unit/EntityList.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MockedProvider } from '@apollo/client/testing';
import { MemoryRouter } from 'react-router-dom';
import EntityList from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/components/EntityList';
import { EntitiesDocument } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

const mocks = [
  {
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
  },
];

describe('EntityList', () => {
  it('renders entity rows from query', async () => {
    render(
      <MockedProvider mocks={mocks} addTypename={false}>
        <MemoryRouter>
          <EntityList />
        </MemoryRouter>
      </MockedProvider>,
    );

    expect(await screen.findByText('Test Entity')).toBeInTheDocument();
  });
});
```

See [component-test-patterns.md](references/component-test-patterns.md) for more patterns.

---

## Hook Test Structure

```ts
// tests/unit/useEntityList.test.ts
import { renderHook, waitFor } from '@testing-library/react';
import { MockedProvider } from '@apollo/client/testing';
import { useEntityList } from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/hooks/useEntityList';
import { EntitiesDocument } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

const wrapper = ({ children }: { children: React.ReactNode }) => (
  <MockedProvider mocks={[...]} addTypename={false}>
    {children}
  </MockedProvider>
);

describe('useEntityList', () => {
  it('returns loading true initially', () => {
    const { result } = renderHook(() => useEntityList(), { wrapper });
    expect(result.current.tableProps.loading).toBe(true);
  });

  it('returns entity data after query resolves', async () => {
    const { result } = renderHook(() => useEntityList(), { wrapper });
    await waitFor(() => {
      expect(result.current.tableProps.dataSource).toHaveLength(1);
    });
  });
});
```

See [hook-test-patterns.md](references/hook-test-patterns.md) for async patterns.

---

## Utility Test Structure

```ts
// tests/unit/utils.test.ts
import { describe, expect, it } from 'vitest';
import { formatDate } from '{{PATH_ALIAS}}{{SHARED_PATH}}/utils/format-date';

describe('formatDate', () => {
  it('returns formatted date string', () => {
    expect(formatDate('2024-01-15')).toBe('15/01/2024');
  });

  it('returns N/A for null input', () => {
    expect(formatDate(null)).toBe('N/A');
  });
});
```

---

## Checklists

### Component test

```
- [ ] Test file at tests/unit/<ComponentName>.test.tsx
- [ ] MockedProvider wraps component (if it uses Apollo)
- [ ] MemoryRouter wraps component (if it uses Link or useNavigate)
- [ ] Queries use getByRole / findByRole / getByText — not getByTestId
- [ ] User interactions use userEvent (not fireEvent)
- [ ] Async data: use findBy* or waitFor()
- [ ] No testing of internal state or implementation details
```

### Hook test

```
- [ ] Test file at tests/unit/use<HookName>.test.ts
- [ ] renderHook used with appropriate wrapper (MockedProvider, Router)
- [ ] Initial loading state tested
- [ ] Resolved data state tested with waitFor
- [ ] Error state tested (if hook exposes error)
```

---

## Rules

| Rule | Detail |
| ---- | ------ |
| ✅ Query by role first | Use `getByRole`, `getByLabelText`, `getByText` |
| ✅ Use `userEvent` | Not `fireEvent` — closer to real browser behavior |
| ✅ `findBy*` for async | Don't use `getBy*` before data resolves |
| ❌ No implementation testing | Test what users see, not internal state |
| ❌ No `getByTestId` first | Use accessible queries instead |

---

## References

- [mock-setup.md](references/mock-setup.md) — Apollo MockedProvider, i18n mock, SVG mock, wrapper factory
- [component-test-patterns.md](references/component-test-patterns.md) — RTL query priority, userEvent, async, form testing
- [hook-test-patterns.md](references/hook-test-patterns.md) — renderHook, waitFor, mutation testing

## Live Docs (Context7 — enable when MCP available)

```
resolve-library-id("vitest")
get-library-docs("/vitest-dev/vitest", topic="mocking")
resolve-library-id("testing library react")
get-library-docs("/testing-library/react-testing-library", topic="renderHook")
```
