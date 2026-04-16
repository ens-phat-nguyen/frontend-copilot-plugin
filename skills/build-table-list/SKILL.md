---
name: build-table-list
description: >
  Use when building a paginated, sortable, filterable table backed by an Apollo
  query. Triggers on: "paginated table", "list view", "table with filters",
  "sortable list", "data table", "add a list of X", "show X in a table",
  "filter and sort X", or any task building a list UI backed by a GraphQL
  query with pagination.
---

# build-table-list

The standard pattern for all data tables. Uses `{{TABLE_CONTROL_HOOK}}` to
manage pagination, sorting, filtering, and URL sync automatically.

---

## When to Use

- Building a paginated list backed by a GraphQL query
- Adding sort columns to an existing table
- Adding filter controls to an existing table
- Building a table that syncs state to URL query params

---

## Required Workflow

**Follow steps in order. Do not skip.**

### Step 1 — Ensure the query exists and is generated

The query must be a paginated query returning `items` + `meta`. If it doesn't
exist yet, create it first (see the `create-graphql-operation` skill).

```graphql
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

Run `{{CODEGEN_COMMAND}}` after writing the `.gql` file.

### Step 2 — Call `{{TABLE_CONTROL_HOOK}}` with correct generics

```ts
import type {
  InputMaybe,
  EntityFilterInput,
  EntitySortInput,
  EntitiesQuery,
} from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
import { EntitiesDocument, SortDirection } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
import { {{TABLE_CONTROL_HOOK}} } from '{{TABLE_HOOK_IMPORT}}';

const {
  data,
  loading,
  onChangeTable,    // pass to Table onChange prop
  getOrderByKey,    // pass to column hook for sort indicators
  onChangeFilters,  // call from filter component
  metaDataFilter,   // pass to filter component for URL restore
  refetch,
} = {{TABLE_CONTROL_HOOK}}<
  EntitiesQuery,                    // TQuery  — the generated query type
  InputMaybe<EntityFilterInput>,    // TFilters — the filter input type
  InputMaybe<EntitySortInput[]>     // TSorts   — the sort input type
>({
  fetchPolicy: 'no-cache',          // always fresh data
  initSorters: [{ createdAt: SortDirection.Desc }],
  queryDocument: EntitiesDocument,
});
```

See [use-table-control.md](references/use-table-control.md) for all options.

### Step 3 — Build the column hook

Create `hooks/useEntityColumns.tsx` — a hook that returns `columns`.

```tsx
import type { TableColumnsType } from 'antd';
import type { SortOrder } from 'antd/es/table/interface';
import type { Dispatch, SetStateAction } from 'react';
import type { Entity } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

interface Props {
  getOrderByKey: (fieldName: string) => SortOrder;
  onOpenDelete: () => void;
  setRowData: Dispatch<SetStateAction<Entity | undefined>>;
}

export default function useEntityColumns({ getOrderByKey, onOpenDelete, setRowData }: Props) {
  const columns: TableColumnsType = [
    {
      dataIndex: 'name',
      key: 'name',
      sortOrder: getOrderByKey('name'),
      sorter: true,
      title: 'Name',
    },
    {
      dataIndex: 'action',
      key: 'action',
      render: (_data, record: Entity) => (
        <button onClick={() => { setRowData(record); onOpenDelete(); }}>
          Delete
        </button>
      ),
      title: 'Actions',
    },
  ];
  return { columns };
}
```

See [column-hook-pattern.md](references/column-hook-pattern.md) for sort config and action cell patterns.

### Step 4 — Wire table props

```tsx
<Table
  columns={columns}
  tableLayout="fixed"
  dataSource={data?.entities.items ?? []}
  loading={loading}
  onChange={onChangeTable}
  pagination={{
    current: data?.entities.meta.page,
    pageSize: data?.entities.meta.size,
    total: data?.entities.meta.totalItems,
  }}
/>
```

### Step 5 — Add a filter component (if needed)

The filter component calls `onChangeFilters` with the typed filter object.
`metaDataFilter` restores filter values from URL on mount.

See [filter-url-sync.md](references/filter-url-sync.md) for the filter pattern.

---

## Checklists

### New table list

```
- [ ] Paginated GraphQL query exists and {{CODEGEN_COMMAND}} has been run
- [ ] {{TABLE_CONTROL_HOOK}} called with correct TQuery, TFilters, TSorts generics
- [ ] fetchPolicy: 'no-cache' set
- [ ] initSorters set (at minimum createdAt: SortDirection.Desc)
- [ ] Column hook created in hooks/useXxxColumns.tsx
- [ ] getOrderByKey passed to columns with sortOrder + sorter: true on sortable columns
- [ ] Table onChange wired to onChangeTable
- [ ] Pagination wired from data?.xxx.meta
- [ ] Delete mutation uses refetchQueries: [XxxDocument]
- [ ] Filter component created and wired (if needed)
```

---

## Rules

| Rule | Detail |
| ---- | ------ |
| ✅ Always use `{{TABLE_CONTROL_HOOK}}` | Never manage pagination/sort/filter state manually |
| ✅ `fetchPolicy: 'no-cache'` | Table data must always be fresh from server |
| ✅ Column definitions in a hook | Allows handlers to be closures; keeps component clean |
| ✅ `sorter: true` + `sortOrder` on sortable columns | Required for sort indicators to work |
| ❌ Never store table data in Zustand | Apollo cache handles server data |
| ❌ No manual pagination state | `{{TABLE_CONTROL_HOOK}}` manages all of it |

---

## References

- [use-table-control.md](references/use-table-control.md) — Full API docs for `{{TABLE_CONTROL_HOOK}}`
- [column-hook-pattern.md](references/column-hook-pattern.md) — Sort config, action columns, rich renders
- [filter-url-sync.md](references/filter-url-sync.md) — Filter components and URL sync

## Live Docs (Context7 — enable when MCP available)

```
resolve-library-id("ant design")
get-library-docs("/ant-design/ant-design", topic="Table")
```
