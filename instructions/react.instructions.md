---
applyTo: '**/*.tsx,**/*.ts'
---

# React Conventions

## Component Definition

Always use plain arrow function components — **never** `React.FC<>`:

```tsx
// ✅ Correct
const PatientCard = ({ name, age }: PatientCardProps) => {
  return <div>{name}</div>;
};

export default PatientCard;

// ❌ Wrong
const PatientCard: React.FC<PatientCardProps> = ({ name, age }) => { ... };
```

- Default export for components; named exports for hooks and utilities.
- Props interfaces use PascalCase without an `I` prefix.
- One component per file; filename matches the component name.

## Props & Children

```tsx
interface EntityCardProps {
  entityId: string;
  name: string;
  isActive?: boolean;
  onSelect: (id: string) => void;
  children?: React.ReactNode;
}

const EntityCard = ({
  entityId,
  name,
  isActive = false,
  onSelect,
  children,
}: EntityCardProps) => {
  return <div onClick={() => onSelect(entityId)}>{children}</div>;
};
```

## Hooks Rules

- Call hooks only at the top level of a component or custom hook.
- Never call hooks inside conditions, loops, or nested functions.
- Custom hooks must start with `use`.

## State Management

```tsx
// ✅ useState for local component state
const [isOpen, setIsOpen] = useState(false);

// ✅ useCallback for handlers passed to memoised children
const handleSelect = useCallback((id: string) => {
  setSelectedId(id);
}, []);

// ✅ useMemo for expensive derived values
const sortedItems = useMemo(
  () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
  [items],
);
```

## useEffect Rules

- Always return a cleanup function when using subscriptions or timers.
- Never use `useEffect` to sync one state from another — derive with `useMemo`.
- Never use `useEffect` for data fetching — use Apollo hooks.

```tsx
// ✅ Cleanup
useEffect(() => {
  const subscription = eventBus.subscribe('event', handler);
  return () => subscription.unsubscribe();
}, [handler]);

// ❌ Avoid — derive with useMemo instead
useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);
```

## Performance

- Use `React.memo` on pure presentational components with stable props.
- Use `useCallback` for event handlers passed to memoised children.
- Avoid passing new object/array literals as props without memoisation.

```tsx
// ✅ Memoised component + stable handler
const ItemRow = React.memo(({ item, onDelete }: ItemRowProps) => (
  <div>{item.name} <button onClick={() => onDelete(item.id)}>Delete</button></div>
));

const ItemList = ({ items }: { items: Item[] }) => {
  const handleDelete = useCallback((id: string) => {
    deleteItem(id);
  }, []);

  return items.map(item => <ItemRow key={item.id} item={item} onDelete={handleDelete} />);
};
```

## Context

Create a custom hook for each context to hide implementation details:

```tsx
const EntityContext = createContext<EntityContextValue | undefined>(undefined);

export const useEntityContext = () => {
  const ctx = useContext(EntityContext);
  if (!ctx) throw new Error('useEntityContext must be used inside EntityProvider');
  return ctx;
};
```
