# Component Test Patterns Reference

## Query priority (in order of preference)

1. `getByRole` — matches ARIA roles. Most accessible queries.
2. `getByLabelText` — form inputs associated with a label.
3. `getByText` — visible text content.
4. `getByPlaceholderText` — input placeholder text.
5. `getByDisplayValue` — current value of form inputs.
6. `getByAltText` — image alt text.
7. `getByTitle` — element title attribute.
8. `getByTestId` — **last resort only** (not visible to users).

## Async rendering with findBy

When data loads asynchronously, use `findBy*` which waits for the element:

```tsx
// ✅ findByText waits up to 1000ms for the element to appear
expect(await screen.findByText('Test Entity')).toBeInTheDocument();

// ❌ getByText fails immediately if data hasn't loaded yet
expect(screen.getByText('Test Entity')).toBeInTheDocument();
```

## waitFor

Use `waitFor` when you need to assert on a condition that resolves asynchronously:

```tsx
await waitFor(() => {
  expect(screen.getByRole('row')).toHaveLength(2); // header + 1 data row
});
```

## userEvent

Use `userEvent` (not `fireEvent`) for user interactions. It simulates real
browser behavior including focus, blur, and keyboard events.

```tsx
import userEvent from '@testing-library/user-event';

const user = userEvent.setup();

// Click a button
await user.click(screen.getByRole('button', { name: 'Create Entity' }));

// Type in an input
await user.type(screen.getByLabelText('Name'), 'New Entity');

// Clear and retype
await user.clear(screen.getByLabelText('Name'));
await user.type(screen.getByLabelText('Name'), 'Updated Name');

// Select from a dropdown
await user.selectOptions(screen.getByLabelText('Status'), 'ACTIVE');
```

## Form testing

```tsx
it('submits form with correct values', async () => {
  const user = userEvent.setup();
  const mutationMock = {
    request: {
      query: CreateEntityDocument,
      variables: { input: { name: 'Test', status: 'ACTIVE' } },
    },
    result: { data: { createEntity: { code: 200, success: true } } },
  };

  render(
    <MockedProvider mocks={[mutationMock]} addTypename={false}>
      <CreateEntityForm />
    </MockedProvider>
  );

  await user.type(screen.getByLabelText('Name'), 'Test');
  await user.click(screen.getByRole('button', { name: 'Create' }));

  // Assert success notification or modal close
  expect(await screen.findByText('Entity created')).toBeInTheDocument();
});
```

## Loading state test

```tsx
it('shows loading indicator while data fetches', () => {
  render(
    <MockedProvider mocks={mocks} addTypename={false}>
      <EntityList />
    </MockedProvider>
  );

  // Before data resolves, loading should be visible
  expect(screen.getByRole('progressbar')).toBeInTheDocument();
  // or: expect(document.querySelector('.ant-spin')).toBeInTheDocument();
});
```

## Empty state test

```tsx
it('shows empty state when no data returned', async () => {
  const emptyMock = {
    request: { query: EntitiesDocument, variables: {...} },
    result: {
      data: {
        entities: { items: [], meta: { page: 1, size: 20, totalItems: 0, totalPages: 0 } },
      },
    },
  };

  render(<MockedProvider mocks={[emptyMock]}><EntityList /></MockedProvider>);
  expect(await screen.findByText('No data')).toBeInTheDocument();
});
```

## Delete confirmation test

```tsx
it('calls delete mutation when user confirms deletion', async () => {
  const user = userEvent.setup();
  const deleteMock = { /* ... */ };

  render(<MockedProvider mocks={[listMock, deleteMock]}><EntityList /></MockedProvider>);

  await screen.findByText('Test Entity');

  // Open delete confirmation
  await user.click(screen.getByRole('button', { name: 'Delete' }));
  // Confirm in modal
  await user.click(screen.getByRole('button', { name: 'Yes, delete' }));

  // Assert entity is removed from list
  await waitFor(() => {
    expect(screen.queryByText('Test Entity')).not.toBeInTheDocument();
  });
});
```
