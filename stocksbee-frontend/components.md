# components.md — React Component Guide (load when building UI)

## Component anatomy
```tsx
// 1. Imports
import { useState } from 'react'
import { cn } from '@/utils/cn'

// 2. Props interface
interface UserCardProps {
  userId: string
  name: string
  role: 'admin' | 'member'
  onEdit?: (id: string) => void
  className?: string
}

// 3. Component (named export)
export function UserCard({ userId, name, role, onEdit, className }: UserCardProps) {
  // 4. Hooks at the top
  const [expanded, setExpanded] = useState(false)

  // 5. Derived values / handlers before return
  const isAdmin = role === 'admin'
  const handleEdit = () => onEdit?.(userId)

  // 6. Return — clean JSX, no logic
  return (
    <div className={cn('rounded-lg border p-4', className)}>
      ...
    </div>
  )
}

// 7. Default export at the bottom
export default UserCard
```

## When to split a component
Split when any of these are true:
- File exceeds ~150 lines
- A JSX block repeats more than twice
- A section has its own distinct state
- The component does more than one thing

## Compound component pattern (for complex UI)
```
UserTable/
  index.ts          ← barrel export
  UserTable.tsx     ← orchestrator
  UserTableRow.tsx  ← row UI
  UserTableFilters.tsx
  useUserTable.ts   ← all logic
```

## Generic UI components (src/components/ui/)
These must be:
- Fully controlled via props (no internal data fetching)
- Style-only — no business logic
- Accept `className` prop for extension
- Accessible (keyboard nav, aria labels)

## Feature components (src/components/features/)
- Can use hooks, stores, and API
- Scoped to one feature domain
- Never imported by `ui/` components

## Prop patterns
```tsx
// Boolean props — omitting = false
<Button disabled />           // not disabled={true}

// Callback props — on[Event] naming
onSubmit, onChange, onDelete

// Render prop for custom content
renderActions?: (item: Item) => React.ReactNode

// Children for slot-style composition
children: React.ReactNode
```
