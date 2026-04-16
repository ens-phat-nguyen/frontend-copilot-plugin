# Ant Design Form Patterns Reference

## Typed useForm

Always type the form instance to get autocomplete on `getFieldValue`:

```ts
import { Form } from 'antd';
import type { EntityFormValues } from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/interfaces';

const [form] = Form.useForm<EntityFormValues>();
```

## Validation rules

```tsx
<Form.Item
  label="Name"
  name="name"
  rules={[
    { required: true, message: 'Name is required' },
    { max: 100, message: 'Name cannot exceed 100 characters' },
  ]}
>
  <Input />
</Form.Item>

<Form.Item
  label="Email"
  name="email"
  rules={[
    { required: true, message: 'Email is required' },
    { type: 'email', message: 'Enter a valid email address' },
  ]}
>
  <Input />
</Form.Item>
```

## setFieldsValue (programmatic update)

Use `form.setFieldsValue()` to populate fields programmatically (e.g. loading
edit data):

```ts
useEffect(() => {
  if (entity) {
    form.setFieldsValue({
      name: entity.name,
      status: entity.status,
      startDate: entity.startDate ? dayjs(entity.startDate) : null,
    });
  }
}, [entity, form]);
```

**Never** use `useState` to mirror form field values — `useForm` manages field
state internally.

## Date fields

Date pickers return `dayjs` objects. The form stores `dayjs | null` but the
API expects an ISO string. Handle this in the conversion hook:

```tsx
// In form component
<Form.Item label="Start Date" name="startDate">
  <DatePicker format="DD/MM/YYYY" />
</Form.Item>

// In conversion hook
startDate: formData.startDate
  ? dayjs(formData.startDate).startOf('day').toISOString()
  : null,
```

## Conditional fields

Use `Form.Item` `dependencies` + `shouldUpdate` for fields that depend on
each other:

```tsx
<Form.Item
  shouldUpdate={(prev, curr) => prev.type !== curr.type}
>
  {({ getFieldValue }) => {
    const type = getFieldValue('type');
    return type === 'RECURRING' ? (
      <Form.Item label="Frequency" name="frequency" rules={[{ required: true }]}>
        <Select>
          <Select.Option value="DAILY">Daily</Select.Option>
          <Select.Option value="WEEKLY">Weekly</Select.Option>
        </Select>
      </Form.Item>
    ) : null;
  }}
</Form.Item>
```

## Form inside a modal

Pass an `onSuccess` callback to the form hook to close the modal after submit:

```tsx
// In the modal parent component
const [isOpen, setIsOpen] = useState(false);
const handleSuccess = () => setIsOpen(false);

<Modal open={isOpen} onCancel={() => setIsOpen(false)} footer={null}>
  <CreateEntityForm onSuccess={handleSuccess} />
</Modal>
```

```ts
// In the form hook
export function useEntityForm(onSuccess?: () => void) {
  const [form] = Form.useForm();
  const [createEntity, { loading }] = useCreateEntityMutation({
    onCompleted(data) {
      if (data.createEntity.success) {
        {{NOTIFICATION_UTIL}}({ message: 'Entity created', type: 'success' });
        form.resetFields();
        onSuccess?.();  // ← closes the modal
      }
    },
  });
}
```

## Form layout

| Layout | Use case |
| ------ | -------- |
| `vertical` | Most forms — label above input |
| `horizontal` | Compact filter forms |
| `inline` | Single-row filter bars |
