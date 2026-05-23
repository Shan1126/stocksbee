# rules.md — Frontend Code Rules (load every session)

## File & folder structure
```
src/
  api/          # API functions (one file per resource)
  components/
    ui/         # Generic reusable UI (Button, Modal, Input)
    features/   # Feature-specific components
    layouts/    # Page layout wrappers
  hooks/        # Custom hooks
  pages/        # Route-level components (thin — delegate to features)
  store/        # Zustand slices
  types/        # Shared TypeScript interfaces/types
  utils/        # Pure utility functions
  router.tsx    # Route definitions
  main.tsx      # Entry point
```

## Component rules
- One component per file
- Props interface defined at the top of the file
- Destructure props in the function signature
- No logic in JSX — extract to variables or hooks before the return
- Max ~150 lines per component file — split if larger

## Import order (enforced by ESLint)
1. React
2. Third-party libraries
3. Internal aliases (`@/components/...`)
4. Relative imports (`./`, `../`)
5. Type-only imports last (`import type ...`)

## Tailwind rules
- Use `cn()` utility (clsx + tailwind-merge) for conditional classes
- Never use arbitrary values (`w-[327px]`) — use design tokens or extend the config
- Mobile-first: write base styles for mobile, add `sm:` / `md:` / `lg:` for larger

## TypeScript rules
- No `any` — use `unknown`, generics, or proper interfaces
- Prefer `interface` over `type` for object shapes
- Use `type` for unions, intersections, and utility types
- Always type function return values explicitly
- Zod schemas are the source of truth — infer TS types from them

## Do / don't
| Do | Don't |
|----|-------|
| `const { data } = useQuery(...)` | Fetch in useEffect |
| `useCallback` on handlers passed as props | Create new functions in JSX |
| Named + default export on every component | Default-only exports |
| `toast.error(err.message)` for user-facing errors | `console.error` only |
| Zustand selectors (`useAuthStore(s => s.user)`) | `useAuthStore()` for everything |
