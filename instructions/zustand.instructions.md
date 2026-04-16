---
applyTo: '**/*.tsx,**/*.ts'
---

# Zustand State Management

## When to Use Zustand

- Global **client-side UI state** that needs to be shared across unrelated components.
- Examples: sidebar open/closed, active modal, notification flags, user preferences.
- Do **not** use Zustand for server data — that lives in the Apollo cache.

## Slice Pattern

Each concern gets its own slice file in `{{STORES_PATH}}/`:

```ts
// {{STORES_PATH}}/ui.slice.ts
import { create } from 'zustand';

interface UIState {
  sidebarOpen: boolean;
  setSidebarOpen: (open: boolean) => void;
  toggleSidebar: () => void;
}

export const useUIStore = create<UIState>(set => ({
  sidebarOpen: true,
  setSidebarOpen: open => set({ sidebarOpen: open }),
  toggleSidebar: () => set(state => ({ sidebarOpen: !state.sidebarOpen })),
}));
```

## Selector Best Practice

Always select the **minimum slice** you need. Selecting the whole store object causes
re-renders on every state change:

```tsx
// ✅ Select only what you need
const sidebarOpen = useUIStore(state => state.sidebarOpen);
const toggleSidebar = useUIStore(state => state.toggleSidebar);

// ❌ Avoid — any state change will re-render this component
const store = useUIStore();
```

For multiple values from the same store, use a shallow equality check:

```tsx
import { useShallow } from 'zustand/react/shallow';

const { sidebarOpen, toggleSidebar } = useUIStore(
  useShallow(state => ({
    sidebarOpen: state.sidebarOpen,
    toggleSidebar: state.toggleSidebar,
  })),
);
```

## Store Index

Re-export all stores from `{{STORES_PATH}}/index.ts` for a clean import surface:

```ts
// {{STORES_PATH}}/index.ts
export { useUIStore } from './ui.slice';
export { useNotificationStore } from './notification.slice';
```

## Rules

| Rule | Detail |
| ---- | ------ |
| ✅ Slice per concern | One file per domain concern |
| ✅ Minimum selector | Always select only the state slice you need |
| ❌ No server data in Zustand | Apollo cache owns all remote data |
| ❌ No `useStore()` without selector | Always pass a selector function |
| ❌ No `useState` for cross-component state | Use Zustand for shared client state |
