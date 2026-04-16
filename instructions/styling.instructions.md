---
applyTo: '**/*.tsx'
---

# Styling Conventions

## Approach Priority

1. **{{CSS_APPROACH}} utility classes** — first choice for all layout, spacing, colour, and typography.
2. **{{UI_LIBRARY}} component props** — for interactive UI components and library-specific styling.
3. **Global component-level CSS overrides** — for library component-level overrides.
4. **`@emotion/styled`** — only when utility classes are genuinely insufficient.
5. **Inline `style={{}}`** — last resort; avoid unless no other option exists.

## Tailwind / Utility Class Usage

Apply utility classes directly in JSX:

```tsx
const Card = ({ name, isActive }: CardProps) => {
  return (
    <div className="flex items-center gap-3 rounded-lg border p-4 shadow-sm">
      <span className="text-sm font-medium text-gray-900">{name}</span>
    </div>
  );
};
```

## Conditional Classes with clsx

Use `clsx` for any conditional or composed class strings:

```tsx
import clsx from 'clsx';

const Card = ({ isActive, isDisabled }: CardProps) => {
  return (
    <div
      className={clsx(
        'rounded-lg border p-4 transition-colors',
        isActive && 'border-blue-500 bg-blue-50',
        isDisabled && 'cursor-not-allowed opacity-50',
        !isActive && !isDisabled && 'border-gray-200 bg-white',
      )}
    >
      ...
    </div>
  );
};
```

## Responsive Design

Use responsive utility class prefixes (e.g., `sm:`, `md:`, `lg:`) for adaptive layouts.
Follow the breakpoint system of your chosen CSS framework.

## Do Not

- ❌ Use inline `style={{}}` when a utility class exists
- ❌ Hard-code hex/rgb colour values in JSX — use design tokens or CSS variables
- ❌ Use `moment.js` — use `dayjs`
- ❌ Duplicate `@emotion/styled` styles that Tailwind can express in one line
