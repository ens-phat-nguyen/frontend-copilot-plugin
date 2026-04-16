---
name: build-form
description: >
  Use when building a form that submits data via an Apollo mutation. Triggers
  on: "create form", "edit form", "form with mutation", "submit form", "add
  form for creating X", "add form for updating X", "modal with form", "drawer
  with form", "multi-step form". Covers single forms, modal forms, and
  multi-step forms with React Context coordination.
---

# build-form

The standard pattern for forms. Uses {{UI_LIBRARY}} `Form` + `useForm` for
field management, a conversion hook to map form values to the API input type,
and a generated Apollo mutation hook for submission.

---

## When to Use

- Building a form to create a new entity
- Building a form to edit an existing entity
- Building a multi-step form wizard
- Adding a modal or drawer with a form

---

## Required Workflow

**Follow steps in order. Do not skip.**

### Step 1 — Ensure the mutation exists

The mutation must be defined and codegen must have been run. If it doesn't
exist, create it first (see `create-graphql-operation` skill).

### Step 2 — Create the form component

Use `Form` with `useForm`. The component should be thin — delegate
all submission logic to a hook.

```tsx
import { Button, Form, Input } from 'antd';
import { useEntityForm } from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/hooks/useEntityForm';

export default function CreateEntityForm() {
  const { form, isSubmitting, handleSubmit } = useEntityForm();

  return (
    <Form form={form} layout="vertical" onFinish={handleSubmit}>
      <Form.Item
        label="Name"
        name="name"
        rules={[{ message: 'Name is required', required: true }]}
      >
        <Input />
      </Form.Item>

      <Button
        disabled={isSubmitting}
        htmlType="submit"
        loading={isSubmitting}
        type="primary"
      >
        Create
      </Button>
    </Form>
  );
}
```

### Step 3 — Create the form hook

The form hook handles: `useForm` instance, form-to-API conversion, mutation
call, success/error notification, and post-submit side effects.

```ts
// {{CONTAINERS_PATH}}/Entities/hooks/useEntityForm.ts
import { Form } from 'antd';
import {
  EntitiesDocument,
  useCreateEntityMutation,
} from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
import { {{NOTIFICATION_UTIL}} } from '{{NOTIFICATION_IMPORT}}';
import { useConvertEntityForm } from './useConvertEntityForm';

export function useEntityForm(onSuccess?: () => void) {
  const [form] = Form.useForm();
  const { getEntityFormValue } = useConvertEntityForm();

  const [createEntityMutation, { loading: isSubmitting }] =
    useCreateEntityMutation({
      onCompleted(data) {
        if (data.createEntity.success) {
          {{NOTIFICATION_UTIL}}({ message: 'Entity created', type: 'success' });
          form.resetFields();
          onSuccess?.();
        }
      },
      onError() {
        {{NOTIFICATION_UTIL}}({
          message: 'Failed to create entity',
          type: 'error',
        });
      },
      refetchQueries: [EntitiesDocument],
    });

  const handleSubmit = (values: EntityFormValues) => {
    createEntityMutation({
      variables: { input: getEntityFormValue(values) },
    });
  };

  return { form, isSubmitting, handleSubmit };
}
```

### Step 4 — Create the conversion hook (if needed)

When form field types differ from API input types (e.g. `dayjs` → ISO string),
create a dedicated conversion hook.

```ts
// {{CONTAINERS_PATH}}/Entities/hooks/useConvertEntityForm.ts
import dayjs from 'dayjs';
import type { CreateEntityInput } from '{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}';
import type { EntityFormValues } from '{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entities/interfaces';

export const useConvertEntityForm = () => {
  const getEntityFormValue = (formData: EntityFormValues): CreateEntityInput => ({
    name: formData.name,
    startDate: formData.startDate
      ? dayjs(formData.startDate).endOf('day').toISOString()
      : null,
  });

  return { getEntityFormValue };
};
```

See [form-to-api-conversion.md](references/form-to-api-conversion.md).

---

## Checklists

### Single form (create or edit)

```
- [ ] Mutation .gql defined and {{CODEGEN_COMMAND}} run
- [ ] Form component uses Form + useForm — no custom state for field values
- [ ] Form hook (useXxxForm) created in hooks/ folder
- [ ] Conversion hook (useConvertXxxForm) created if form ≠ API types
- [ ] loading (isSubmitting) from mutation tuple wired to button disabled + loading props
- [ ] onCompleted: {{NOTIFICATION_UTIL}} success + form.resetFields() + onSuccess?.()
- [ ] onError: {{NOTIFICATION_UTIL}} error
- [ ] refetchQueries: [XxxDocument] on mutation
- [ ] All labels/messages go through t() — no hardcoded strings
```

### Multi-step form

```
- [ ] All of the above, plus:
- [ ] React Context created for cross-step shared state
- [ ] Context provider wraps the multi-step container
- [ ] Each step reads/writes via useContext — not prop drilling
- [ ] Final submit step calls all conversion hooks and submits once
```

---

## Rules

| Rule | Detail |
| ---- | ------ |
| ✅ `useForm` for all forms | Never use `useState` to mirror form field values |
| ✅ Separate conversion hook | Keep form→API type mapping out of the form hook |
| ✅ Loading on submit button | Always disable + show spinner while mutation in-flight |
| ✅ Reset after success | Call `form.resetFields()` in `onCompleted` |
| ❌ No `useEffect` to sync form state | Use `form.setFieldsValue()` for programmatic updates |

---

## References

- [antd-form-patterns.md](references/antd-form-patterns.md) — Typed useForm, validation, date fields, form in modal
- [multi-step-form.md](references/multi-step-form.md) — React Context coordination for multi-step forms
- [form-to-api-conversion.md](references/form-to-api-conversion.md) — Conversion hook patterns

## Live Docs (Context7 — enable when MCP available)

```
resolve-library-id("ant design")
get-library-docs("/ant-design/ant-design", topic="Form")
get-library-docs("/ant-design/ant-design", topic="useForm")
```
