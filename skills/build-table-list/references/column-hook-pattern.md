# Column Hook Pattern Reference

## Why a hook, not a constant?

Column definitions live in a hook (`useXxxColumns`) rather than a constant
so that action handlers can be closures over component state. If you put
columns in a `const` outside the component, you can't access modal open/close
functions or `setRowData`.

## Basic column hook

```tsx
// hooks/useEntityColumns.tsx
import type { TableColumnsType } from 'antd';
import type { SortOrder } from 'antd/es/table/interface';
import type { Dispatch, SetStateAction } from 'react';
import { useTranslation } from 'react-i18next';
import type { Entity } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

interface Props {
  getOrderByKey: (fieldName: string) => SortOrder;
  onOpenEdit?: () => void;
  onOpenDelete?: () => void;
  setRowData?: Dispatch<SetStateAction<Entity | undefined>>;
}

export default function useEntityColumns({
  getOrderByKey,
  onOpenEdit,
  onOpenDelete,
  setRowData,
}: Props) {
  const { t } = useTranslation();

  const columns: TableColumnsType<Entity> = [
    {
      dataIndex: 'name',
      key: 'name',
      sortOrder: getOrderByKey('name'),
      sorter: true,
      title: t('entities.columns.name'),
      width: 200,
    },
    {
      dataIndex: 'status',
      key: 'status',
      title: t('entities.columns.status'),
      width: 120,
    },
    {
      dataIndex: 'createdAt',
      key: 'createdAt',
      sortOrder: getOrderByKey('createdAt'),
      sorter: true,
      title: t('entities.columns.createdAt'),
      width: 160,
    },
  ];

  return { columns };
}
```

## Sortable column config

For a column to support sorting:
1. Set `sorter: true` — tells Ant Design this column is sortable
2. Set `sortOrder: getOrderByKey('fieldName')` — reflects current sort state
3. The `fieldName` must match the GraphQL sort input field name exactly

```tsx
{
  dataIndex: 'createdAt',
  key: 'createdAt',
  sortOrder: getOrderByKey('createdAt'),  // ← reflects current sort
  sorter: true,                           // ← enables sort click
  title: 'Created At',
  width: 160,
},
```

## Link column

```tsx
import { Link } from 'react-router-dom';

{
  dataIndex: 'name',
  key: 'name',
  render: (name: string, record: Entity) => (
    <Link to={`/entities/${record.id}`}>{name}</Link>
  ),
  title: 'Name',
  width: 200,
},
```

## Action column (edit + delete)

```tsx
{
  dataIndex: 'action',
  key: 'action',
  render: (_: unknown, record: Entity) => (
    <div className="flex gap-2">
      <button
        onClick={() => {
          setRowData?.(record);
          onOpenEdit?.();
        }}
      >
        Edit
      </button>
      <button
        onClick={() => {
          setRowData?.(record);
          onOpenDelete?.();
        }}
      >
        Delete
      </button>
    </div>
  ),
  title: 'Actions',
  width: 100,
},
```

## Width guidelines

| Column type | Recommended width |
| ----------- | ----------------- |
| ID / code | 80–100 |
| Short name | 150–200 |
| Long name / description | 250–350 |
| Status badge | 100–130 |
| Date | 140–160 |
| Actions | 80–120 |

## i18n in columns

Always use `t()` for column titles:

```tsx
title: t('entities.columns.name'),      // ✅
title: 'Name',                           // ❌ hardcoded
```
