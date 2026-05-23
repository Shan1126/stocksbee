# state.md — State Management Guide (load when touching state)

## Decision tree: where does this state live?

```
Is it server data (fetched from API)?
  → YES: React Query (useQuery / useMutation)

Is it needed by 3+ components across different branches?
  → YES: Zustand store

Is it URL-representable (filters, pagination, active tab)?
  → YES: useSearchParams()

Is it only used within one component or its children?
  → YES: useState / useReducer
```

## React Query conventions
```tsx
// Query key factory (src/api/[resource].keys.ts)
export const userKeys = {
  all: ['users'] as const,
  list: (filters: UserFilters) => [...userKeys.all, 'list', filters] as const,
  detail: (id: string) => [...userKeys.all, 'detail', id] as const,
}

// Query hook (src/hooks/useUsers.ts)
export function useUsers(filters: UserFilters) {
  return useQuery({
    queryKey: userKeys.list(filters),
    queryFn: () => fetchUsers(filters),
    staleTime: 5 * 60 * 1000, // 5 min
  })
}

// Mutation hook
export function useCreateUser() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: createUser,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: userKeys.all }),
  })
}
```

## Zustand conventions
```tsx
// src/store/authStore.ts
interface AuthState {
  user: User | null
  token: string | null
  setAuth: (user: User, token: string) => void
  clearAuth: () => void
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      setAuth: (user, token) => set({ user, token }),
      clearAuth: () => set({ user: null, token: null }),
    }),
    { name: 'auth-storage' }
  )
)

// Selectors (export separately — prevents re-render on unrelated state change)
export const useAuthUser = () => useAuthStore((s) => s.user)
export const useIsAuthenticated = () => useAuthStore((s) => !!s.token)
```

## Anti-patterns to avoid
- `useEffect` for data fetching — use React Query
- Storing derived state — compute it from source state
- Putting server data in Zustand — it belongs in React Query cache
- `useAuthStore()` without a selector — subscribes to ALL store changes
