# Routing Reference

## Router file structure

The main router is defined in `{{ROUTERS_FILE}}`. All routes are registered here.

## Adding a route

```tsx
// Step 1: Import the page component
import NewFeaturePage from '{{PATH_ALIAS}}{{PAGES_PATH}}/new-feature';

// Step 2: Add a route entry inside the children array
{
  element: <NewFeaturePage />,
  path: 'new-feature',
},
```

## Route with URL params

```tsx
// {{PAGES_PATH}}/entity-detail/[id].tsx
import EntityDetail from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/components/EntityDetail';

const EntityDetailPage = () => <EntityDetail />;
export default EntityDetailPage;

// Route registration:
{
  element: <EntityDetailPage />,
  path: 'entities/:id',
},
```

Reading the param inside the container:

```ts
// {{CONTAINERS_PATH}}/Entities/hooks/useEntityIdParam.ts
import { useParams } from 'react-router-dom';

const useEntityIdParam = () => {
  const { id } = useParams<{ id: string }>();
  return id ?? '';
};
```

## ProtectedRoute (authentication guard)

All authenticated routes must be children of `<ProtectedRoute>`:

```tsx
// In {{ROUTERS_FILE}}
import ProtectedRoute from './ProtectedRoute';

<Route element={<ProtectedRoute />}>
  <Route path="/dashboard" element={<DashboardPage />} />
  <Route path="/entities" element={<EntitiesPage />} />
</Route>
```

## ProtectedPermission (authorization guard)

For role or permission-restricted routes:

```tsx
// {{ROUTERS_FILE}}
import ProtectedRoutePermission from './ProtectedRoutePermission';

{
  element: (
    <ProtectedRoutePermission
      access={{
        roles: ['ADMIN', 'MANAGER'],
        permission: ['VIEW_ENTITIES'],
      }}
      element={<EntitiesPage />}
    />
  ),
  path: 'entities',
},
```

The `access` prop accepts:
- `roles: string[]` — allowed user roles
- `permission: string[]` — required permission keys

## Nested routes (detail + sub-pages)

```tsx
{
  element: <ProtectedRoute />,
  children: [
    {
      path: 'entities',
      children: [
        { element: <EntitiesListPage />, index: true },
        { element: <EntityDetailPage />, path: ':id' },
        { element: <CreateEntityPage />, path: 'create' },
      ],
    },
  ],
},
```

## Navigation

Always use `useNavigate` — never `window.location`:

```tsx
import { useNavigate, useParams } from 'react-router-dom';

const navigate = useNavigate();
navigate('/entities');                      // absolute
navigate(`/entities/${id}`);               // with param
navigate(-1);                              // go back
navigate('/login', { replace: true });     // replace history entry
```
