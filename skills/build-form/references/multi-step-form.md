# Multi-Step Form Reference

## When to use a multi-step form

When a single form has too many fields for one screen, or when the form has
logical stages (e.g. personal info → contact info → preferences → review).

## Architecture: React Context as the coordination layer

Each step has its own `Form` instance. A shared React Context holds the
cross-step state and exposes the `handleFinalSubmit` function that the last
step calls.

```
MultiStepFormProvider (Context)
├── StepOne — has its own Form instance, writes to context
├── StepTwo — has its own Form instance, writes to context
└── StepThree (final) — calls context.handleSubmit()
```

## Context setup

```tsx
// {{CONTAINERS_PATH}}/Entities/contexts/CreateEntityContext.tsx
import { createContext, useContext, useState } from 'react';
import type { StepOneValues, StepTwoValues } from '../interfaces';

interface CreateEntityContextValue {
  stepOneValues: StepOneValues | null;
  stepTwoValues: StepTwoValues | null;
  setStepOneValues: (values: StepOneValues) => void;
  setStepTwoValues: (values: StepTwoValues) => void;
  handleFinalSubmit: () => void;
  isSubmitting: boolean;
  currentStep: number;
  goToStep: (step: number) => void;
}

const CreateEntityContext = createContext<CreateEntityContextValue | undefined>(undefined);

export const useCreateEntityContext = () => {
  const ctx = useContext(CreateEntityContext);
  if (!ctx) throw new Error('useCreateEntityContext must be inside CreateEntityProvider');
  return ctx;
};

export const CreateEntityProvider = ({ children }: { children: React.ReactNode }) => {
  const [stepOneValues, setStepOneValues] = useState<StepOneValues | null>(null);
  const [stepTwoValues, setStepTwoValues] = useState<StepTwoValues | null>(null);
  const [currentStep, setCurrentStep] = useState(0);

  // Mutation hook lives here — at the orchestrator level
  const [createEntity, { loading: isSubmitting }] = useCreateEntityMutation({
    onCompleted(data) {
      if (data.createEntity.success) {
        {{NOTIFICATION_UTIL}}({ message: 'Entity created', type: 'success' });
      }
    },
  });

  const handleFinalSubmit = () => {
    if (!stepOneValues || !stepTwoValues) return;
    createEntity({
      variables: {
        input: {
          ...convertStepOne(stepOneValues),
          ...convertStepTwo(stepTwoValues),
        },
      },
    });
  };

  return (
    <CreateEntityContext.Provider
      value={{
        stepOneValues,
        stepTwoValues,
        setStepOneValues,
        setStepTwoValues,
        handleFinalSubmit,
        isSubmitting,
        currentStep,
        goToStep: setCurrentStep,
      }}
    >
      {children}
    </CreateEntityContext.Provider>
  );
};
```

## Step component pattern

Each step validates its form, saves to context, then advances:

```tsx
// Step1.tsx
import { Form } from 'antd';
import { useCreateEntityContext } from '../contexts/CreateEntityContext';

export default function Step1() {
  const [form] = Form.useForm<StepOneValues>();
  const { setStepOneValues, goToStep } = useCreateEntityContext();

  const handleNext = async () => {
    try {
      const values = await form.validateFields();
      setStepOneValues(values);
      goToStep(1);
    } catch {
      // validation failed — Ant Design shows field errors automatically
    }
  };

  return (
    <Form form={form} layout="vertical">
      <Form.Item name="name" label="Name" rules={[{ required: true }]}>
        <Input />
      </Form.Item>
      <button onClick={handleNext}>Next</button>
    </Form>
  );
}
```

## Final step

The final step calls `handleFinalSubmit()` from context:

```tsx
export default function StepFinal() {
  const { handleFinalSubmit, isSubmitting } = useCreateEntityContext();

  return (
    <div>
      <p>Review and submit</p>
      <button disabled={isSubmitting} onClick={handleFinalSubmit}>
        Submit
      </button>
    </div>
  );
}
```

## Rules

| Rule | Detail |
| ---- | ------- |
| ✅ One mutation call at the end | Never fire mutations from intermediate steps |
| ✅ Context at the orchestrator | Multi-step state lives in context, not prop drilling |
| ✅ Validate before advancing | Call `form.validateFields()` before `goToStep()` |
| ❌ No shared form instance | Each step has its own `Form.useForm()` |
