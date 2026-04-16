---
applyTo: "{{PAGES_PATH}}/**,{{ROUTERS_DIR}}/**"
---

# Routing Conventions

## Overview

Routes are defined in `{{ROUTERS_FILE}}` using `{{ROUTING_LIB}}`. Every page file
under `{{PAGES_PATH}}/` is a thin wrapper — all logic belongs in `{{CONTAINERS_PATH}}/`.

## Thin Page Wrapper Pattern

A page file should do nothing more than import and render the container component:

```tsx
// {{PAGES_PATH}}/entities/index.tsx ✅
import EntityList from "{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/components/EntityList";

const EntitiesPage = () => <EntityList />;

export default EntitiesPage;
```

```tsx
// {{PAGES_PATH}}/entity-detail/[id].tsx ✅
import EntityDetail from "{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/components/EntityDetail";

const EntityDetailPage = () => <EntityDetail />;

export default EntityDetailPage;
```

No data fetching, no hooks (beyond router hooks for params), no business logic
inside page files.

## Reading Route Params

Use React Router hooks inside the container or its hooks, not in the page file:

```tsx
// {{CONTAINERS_PATH}}/Entities/hooks/useEntityIdParam.ts
import { useParams } from "react-router-dom";

const useEntityIdParam = () => {
  const { id } = useParams<{ id: string }>();
  return id ?? "";
};

export default useEntityIdParam;
```

## Protected Routes

Wrap authenticated routes with `ProtectedRoute`:

```tsx
// {{ROUTERS_FILE}}
import ProtectedRoute from "./ProtectedRoute";

<Route element={<ProtectedRoute />}>
  <Route path="/entities" element={<EntitiesPage />} />
  <Route path="/entities/:id" element={<EntityDetailPage />} />
</Route>;
```

Permission-gated routes use `ProtectedRoutePermission`:

```tsx
<Route element={<ProtectedRoutePermission permission="entities.write" />}>
  <Route path="/entities/new" element={<CreateEntityPage />} />
</Route>
```

## Navigation

Use React Router's `useNavigate` for programmatic navigation; never manipulate
`window.location`:

```tsx
import { useNavigate } from "react-router-dom";

const navigate = useNavigate();
navigate("/entities");
navigate(`/entities/${id}`);
navigate(-1); // go back
```

## Rules

| Rule                            | Detail                                                         |
| ------------------------------- | -------------------------------------------------------------- |
| ✅ Pages are thin               | Pages render only the layout + container component             |
| ✅ Logic in containers          | All data fetching and business logic in `{{CONTAINERS_PATH}}/` |
| ✅ Use `{{PATH_ALIAS}}` aliases | Never use relative paths for cross-module imports              |
| ❌ No logic in pages            | `{{PAGES_PATH}}/` is for route entry points only               |
