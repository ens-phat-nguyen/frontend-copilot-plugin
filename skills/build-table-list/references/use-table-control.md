# useTableControl Reference

## Overview

`{{TABLE_CONTROL_HOOK}}` manages pagination, sorting, filtering, and URL sync
for all data tables. Import it from `{{TABLE_HOOK_IMPORT}}`.

## Signature

```ts
function {{TABLE_CONTROL_HOOK}}<TQuery, TFilters, TSorts>(
  options: TableControlOptions<TQuery, TFilters, TSorts>
): TableControlReturn<TQuery>
```

## Options

| Option | Type | Required | Description |
| ------ | ---- | -------- | ----------- |
| `queryDocument` | `DocumentNode` | ✅ | The generated `XxxDocument` constant |
| `fetchPolicy` | `WatchQueryFetchPolicy` | ✅ | Always `'no-cache'` for list views |
| `initSorters` | `TSorts` | ✅ | Default sort order (e.g. `[{ createdAt: SortDirection.Desc }]`) |
| `initFilter` | `TFilters` | ❌ | Default filter values (merged with URL state) |
| `fixedFilter` | `TFilters` | ❌ | Filters the user cannot change (e.g. scope by current user) |
| `initPagination` | `{ page: number; size: number }` | ❌ | Default page/size (defaults to page 1, size 20) |

### `initFilter` vs `fixedFilter`

- `initFilter` — merged into the initial filter state; user can override by changing filter UI
- `fixedFilter` — always applied server-side regardless of what the user sets; user cannot clear it

## Return values

| Value | Type | Description |
| ----- | ---- | ----------- |
| `data` | `TQuery \| undefined` | Query result data |
| `loading` | `boolean` | True while fetching |
| `onChangeTable` | `TableProps['onChange']` | Pass directly to Ant Design `Table` `onChange` |
| `getOrderByKey` | `(field: string) => SortOrder` | Returns sort order for a column's `sortOrder` prop |
| `onChangeFilters` | `(filters: TFilters) => void` | Call from filter component when filters change |
| `metaDataFilter` | `TFilters` | Current filter state (restored from URL on mount) |
| `refetch` | `() => void` | Manually trigger a refetch |

## Generic type parameters

| Parameter | Binds to | Example |
| --------- | -------- | ------- |
| `TQuery` | The generated query return type | `EntitiesQuery` |
| `TFilters` | The filter input type | `InputMaybe<EntityFilterInput>` |
| `TSorts` | The sort input array type | `InputMaybe<EntitySortInput[]>` |

## URL sync behaviour

`{{TABLE_CONTROL_HOOK}}` automatically syncs pagination, sort, and filter state
to the URL query string. When the user refreshes or shares the URL, the table
restores to the same state. `metaDataFilter` provides the current filter values
for pre-populating filter form fields on mount.

## Full example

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
  onChangeTable,
  getOrderByKey,
  onChangeFilters,
  metaDataFilter,
} = {{TABLE_CONTROL_HOOK}}<
  EntitiesQuery,
  InputMaybe<EntityFilterInput>,
  InputMaybe<EntitySortInput[]>
>({
  fetchPolicy: 'no-cache',
  initSorters: [{ createdAt: SortDirection.Desc }],
  queryDocument: EntitiesDocument,
  initFilter: { status: undefined },         // optional: default filter
  fixedFilter: { assignedUserId: currentUserId }, // optional: locked filter
});
```
