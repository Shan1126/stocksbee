# context.md — Frontend Architecture Map (update as project grows)

## Component tree (high level)
```
App
├── Router
│   ├── PublicLayout
│   │   ├── /login → LoginPage
│   │   └── / → LandingPage
│   └── ProtectedLayout (auth guard)
│       ├── /dashboard → DashboardPage
│       ├── /[resource] → [Resource]ListPage
│       └── /[resource]/:id → [Resource]DetailPage
└── Providers (QueryClient, ToastProvider, ThemeProvider)
```

## State ownership map
| State | Lives in | Accessed via |
|-------|----------|--------------|
| Auth user + token | `authStore` (Zustand) | `useAuthUser()` hook |
| Server data | React Query cache | `use[Resource]Query()` hooks |
| Form state | React Hook Form local | component-level |
| UI state (modals, drawers) | component local or `uiStore` | useState / useUIStore |
| Filters / pagination | URL search params | `useSearchParams()` |

## API layer
- All API calls live in `src/api/[resource].ts`
- Use the shared axios instance from `src/api/client.ts`
- The instance automatically attaches the JWT Authorization header
- On 401, the interceptor clears auth and redirects to /login

## Key shared components
| Component | Location | Purpose |
|-----------|----------|---------|
| `<Button>` | ui/Button | Primary CTA, variants: primary/secondary/ghost/danger |
| `<Modal>` | ui/Modal | Accessible dialog wrapper |
| `<PageLayout>` | layouts/PageLayout | Sidebar + header shell |
| `<DataTable>` | ui/DataTable | Sortable, paginated table |
| `<Skeleton>` | ui/Skeleton | Loading placeholder |
| `<EmptyState>` | ui/EmptyState | Zero-data placeholder |

## Module boundaries
- `pages/` → can import from `features/`, `hooks/`, `store/`
- `features/` → can import from `ui/`, `hooks/`, `store/`, `api/`
- `ui/` → NO imports from `features/`, `store/`, or `api/` (pure UI only)
- `hooks/` → can import from `api/`, `store/`
- `api/` → NO React imports (pure functions)
