# Filter and URL Sync Reference

## Filter component pattern

The filter component calls `onChangeFilters` when any filter value changes.
`metaDataFilter` provides the current state (restored from URL) for pre-populating
fields on mount.

```tsx
// {{CONTAINERS_PATH}}/Entities/components/EntityFilters/EntityFilters.tsx
import { Input, Select } from 'antd';
import { useTranslation } from 'react-i18next';
import type { InputMaybe, EntityFilterInput } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';

interface Props {
  onChangeFilters: (filters: InputMaybe<EntityFilterInput>) => void;
  metaDataFilter: InputMaybe<EntityFilterInput>;
}

const EntityFilters = ({ onChangeFilters, metaDataFilter }: Props) => {
  const { t } = useTranslation();

  const handleSearchChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    onChangeFilters({ ...metaDataFilter, search: e.target.value || undefined });
  };

  const handleStatusChange = (value: string | undefined) => {
    onChangeFilters({ ...metaDataFilter, status: value || undefined });
  };

  return (
    <div className="flex gap-3">
      <Input
        allowClear
        defaultValue={metaDataFilter?.search ?? ''}
        onChange={handleSearchChange}
        placeholder={t('entities.placeholders.search')}
        style={{ width: 240 }}
      />
      <Select
        allowClear
        defaultValue={metaDataFilter?.status}
        onChange={handleStatusChange}
        placeholder={t('entities.placeholders.selectStatus')}
        style={{ width: 160 }}
      >
        <Select.Option value="ACTIVE">Active</Select.Option>
        <Select.Option value="INACTIVE">Inactive</Select.Option>
      </Select>
    </div>
  );
};

export default EntityFilters;
```

## onChangeFilters signature

```ts
onChangeFilters: (filters: TFilters) => void
```

Always spread `metaDataFilter` when changing a single filter field to preserve
other active filters:

```ts
// ✅ Preserve other filters
onChangeFilters({ ...metaDataFilter, search: value });

// ❌ Wipes all other filters
onChangeFilters({ search: value });
```

## Debounced search

For search inputs, debounce the `onChangeFilters` call to avoid excessive
API requests on every keystroke:

```ts
import { useDebounceFn } from 'ahooks'; // or useDebounce from {{SHARED_PATH}}/hooks

const { run: debouncedSearch } = useDebounceFn(
  (value: string) => {
    onChangeFilters({ ...metaDataFilter, search: value || undefined });
  },
  { wait: 300 },
);
```

## Date range filter

```tsx
import { DatePicker } from 'antd';
import type { RangePickerProps } from 'antd/es/date-picker';
import dayjs from 'dayjs';

const handleDateRangeChange: RangePickerProps['onChange'] = (dates) => {
  onChangeFilters({
    ...metaDataFilter,
    startDate: dates?.[0] ? dayjs(dates[0]).startOf('day').toISOString() : undefined,
    endDate: dates?.[1] ? dayjs(dates[1]).endOf('day').toISOString() : undefined,
  });
};

<DatePicker.RangePicker onChange={handleDateRangeChange} />
```

## URL sync behaviour

- Pagination, sort, and filter state are all synced to the URL automatically.
- On page refresh or sharing a URL, the table restores to the same state.
- `metaDataFilter` holds the current filter values — use it to pre-populate
  filter form fields using `defaultValue` (not `value`) to avoid controlled/uncontrolled conflicts.

## MetaDataFilter type

`metaDataFilter` is typed as `TFilters` (the third generic you passed to
`{{TABLE_CONTROL_HOOK}}`). It can be `undefined` on first load before URL
params are parsed, so always use optional chaining: `metaDataFilter?.search`.
