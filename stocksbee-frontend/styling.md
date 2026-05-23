# styling.md — Styling Guide (load when working on UI)

## Tailwind setup
- Config: `tailwind.config.ts` — extend theme here, never use arbitrary values
- Utility: `src/utils/cn.ts` — always use `cn()` for conditional classes
- Global styles: `src/index.css` — base layer only, no component styles

## cn() usage
```tsx
import { cn } from '@/utils/cn'

// Conditional classes
<div className={cn('base-class', isActive && 'active-class', className)} />

// Variant pattern
const variants = {
  primary: 'bg-blue-600 text-white hover:bg-blue-700',
  secondary: 'bg-gray-100 text-gray-900 hover:bg-gray-200',
  danger: 'bg-red-600 text-white hover:bg-red-700',
}
<button className={cn('px-4 py-2 rounded-md font-medium', variants[variant])} />
```

## Spacing scale (stick to these)
- `4` = 16px (standard padding)
- `6` = 24px (section padding)
- `8` = 32px (large gap)
- `px-4 py-2` = standard button
- `p-4` = standard card padding
- `gap-4` = standard flex/grid gap

## Responsive breakpoints (mobile-first)
```
base  → mobile  (< 640px)
sm:   → 640px+
md:   → 768px+
lg:   → 1024px+
xl:   → 1280px+
```

## Color usage
- Use semantic Tailwind color names — not hardcoded hex
- Primary actions: `blue-600` / `blue-700` hover
- Danger actions: `red-600` / `red-700` hover
- Neutral surfaces: `gray-50`, `gray-100`, `gray-200`
- Text: `gray-900` (primary), `gray-600` (secondary), `gray-400` (placeholder)
- Borders: `gray-200` (default), `gray-300` (focused)

## Dark mode
- Use `dark:` prefix classes
- Ensure all text/bg pairs meet WCAG AA contrast
