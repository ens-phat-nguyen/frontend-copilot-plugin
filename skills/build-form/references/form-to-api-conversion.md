# Form-to-API Conversion Reference

## Why a separate conversion hook?

Form fields often use different types than the API input:

| Form field type | API input type | Conversion needed |
| --------------- | -------------- | ----------------- |
| `dayjs` object | ISO 8601 string | `dayjs(value).toISOString()` |
| `dayjs \| null` | `string \| null` | Check for null before converting |
| Ant Design `Upload` file list | base64 / file URL | Extract from `fileList[0]` |
| Nested form object | Flat input fields | Destructure / spread |
| `undefined` field | `null` | Replace undefined with null |

Keeping conversion logic out of the form hook keeps each file focused.

## Basic conversion hook

```ts
// {{CONTAINERS_PATH}}/Entities/hooks/useConvertEntityForm.ts
import dayjs from 'dayjs';
import type { CreateEntityInput } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
import type { EntityFormValues } from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/interfaces';

export const useConvertEntityForm = () => {
  const getEntityFormValue = (
    formData: EntityFormValues,
  ): CreateEntityInput => ({
    name: formData.name,
    status: formData.status,
    startDate: formData.startDate
      ? dayjs(formData.startDate).startOf('day').toISOString()
      : null,
    notes: formData.notes ?? null,
  });

  return { getEntityFormValue };
};
```

## Date conversion patterns

```ts
// End of day (inclusive end date)
endDate: dayjs(formData.endDate).endOf('day').toISOString()

// Start of day (inclusive start date)
startDate: dayjs(formData.startDate).startOf('day').toISOString()

// Exact time (time picker)
appointmentTime: dayjs(formData.appointmentTime).toISOString()

// Nullable date
dueDate: formData.dueDate
  ? dayjs(formData.dueDate).endOf('day').toISOString()
  : null,
```

## Extracting from nested objects

```ts
// Form has { address: { street, city, postcode } }
// API wants { street, city, postcode } at the top level
const getEntityFormValue = (formData: EntityFormValues): CreateEntityInput => ({
  name: formData.name,
  street: formData.address.street,
  city: formData.address.city,
  postcode: formData.address.postcode,
});
```

## Handling undefined → null

The API often expects `null` for empty optional fields, but Ant Design form
returns `undefined` for untouched fields:

```ts
// ✅ Replace undefined with null
notes: formData.notes ?? null,
description: formData.description || null,

// ❌ Sends undefined to the API
notes: formData.notes,
```

## Edit form conversion

For edit forms, merge the existing entity fields with the form changes:

```ts
export const useConvertEntityForm = () => {
  const getCreateFormValue = (formData: EntityFormValues): CreateEntityInput => ({
    name: formData.name,
    startDate: formData.startDate
      ? dayjs(formData.startDate).toISOString()
      : null,
  });

  const getUpdateFormValue = (
    id: string,
    formData: EntityFormValues,
  ): UpdateEntityInput => ({
    id,
    ...getCreateFormValue(formData),
  });

  return { getCreateFormValue, getUpdateFormValue };
};
```
