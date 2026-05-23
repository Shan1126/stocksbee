# prompts.md — Reusable Cursor Prompts (Frontend)

---

## Component creation

```
Create a new React component called [ComponentName] in src/components/[folder]/.
Use TypeScript, functional component, named export. Props interface at the top.
No inline styles — use Tailwind classes only. Include a default export at the bottom.
```

```
Refactor [ComponentName] into smaller sub-components. Keep the parent as the
orchestrator. Move each logical section into its own file in the same folder.
Export all from an index.ts barrel file.
```

```
Convert [ComponentName] from a one-off component into a reusable one.
Extract hardcoded values into props with sensible defaults. Add JSDoc to each prop.
```

---

## Pages and routing

```
Create a new page at src/pages/[PageName].tsx. Add the route to the router config
at src/router.tsx. The page should have a loading state, error boundary wrapper,
and a basic layout using the existing <PageLayout> component.
```

```
Add a protected route for [path]. Use the existing auth context to check if the
user is logged in. Redirect to /login if not. Preserve the intended destination
in location state so we can redirect back after login.
```

---

## Forms

```
Build a form for [purpose] using React Hook Form. Fields: [list fields].
Validation with Zod schema — define the schema first, then infer the TypeScript
type from it. Show inline errors under each field. Disable submit while loading.
On success call [callback or API endpoint].
```

```
Add a confirmation dialog before the [action] form submits. Use the existing
<Modal> component. The dialog should show a summary of what will be submitted.
```

---

## Custom hooks

```
Extract the data-fetching logic in [ComponentName] into a custom hook called
use[ResourceName]. The hook should handle loading, error, and data states.
Accept optional params for filtering. Return { data, isLoading, error, refetch }.
```

```
Create a useDebounce hook that wraps a value with a configurable delay (default 300ms).
Use it in [ComponentName] to debounce the [input/search] field before firing the API call.
```

```
Create a useLocalStorage hook that syncs a piece of state to localStorage.
Handle JSON serialization/deserialization and SSR-safe access.
```

---

## API integration

```
Add an API call to [endpoint] in src/api/[resource].ts using the existing axios
instance. Export a typed function. Return type should match the API response shape
in api.md. Handle 401 by triggering a logout via auth context.
```

```
Wrap the [ComponentName] data fetch in React Query. Use queryKey: ['[resource]', params].
Add staleTime of 5 minutes. Handle loading and error states using isLoading and isError
from the query. Invalidate the query after a successful mutation.
```

---

## State management

```
Create a Zustand slice for [feature] in src/store/[feature]Store.ts.
State shape: [describe shape]. Include actions: [list actions].
Use immer middleware for nested updates. Export the store and individual
selectors — no useStore calls inside components, only selectors.
```

```
Move the [piece of state] from [ComponentName] up to the nearest shared parent
or into the [store]. Identify all components that read or write this state and
update them to use the shared source.
```

---

## Refactoring

```
Audit [ComponentName] for performance issues. Look for: missing dependency arrays
in useEffect, expensive computations not wrapped in useMemo, event handlers not
wrapped in useCallback, and unnecessary re-renders. Fix each one and add a comment
explaining why.
```

```
This component is over 200 lines. Break it up. Keep the parent file as the
container/page. Extract: (1) UI sub-components, (2) business logic into hooks,
(3) constants into a separate constants.ts. Do not change any behavior.
```

---

## Testing

```
Write React Testing Library tests for [ComponentName]. Cover: (1) renders without
crashing, (2) shows loading state, (3) shows error state, (4) renders data correctly,
(5) user interactions trigger the right callbacks. Mock API calls with MSW handlers
in src/mocks/handlers.ts.
```

```
Write a test for the use[HookName] custom hook using renderHook from
@testing-library/react. Test the happy path and the error path.
```

---

## Accessibility

```
Audit [ComponentName] for accessibility. Check: keyboard navigation, aria labels
on interactive elements, focus management in modals/drawers, color contrast,
and screen reader announcements for dynamic content. Fix each issue found.
```

```
Add skeleton loading states to [ComponentName]. Match the skeleton shape to the
actual content layout. Use the existing <Skeleton> component. Show the skeleton
while isLoading is true, then transition to real content.
```

---

## Quick inline chat prompts (Cmd+K)

- `Add prop [propName: type] with default [value]`
- `Extract this JSX block into a component called [Name]`
- `Make this responsive for mobile — add sm: breakpoints`
- `Add an empty state when [array] is empty`
- `Convert this to use optional chaining and nullish coalescing`
- `Add TypeScript types to everything in this file that is currently typed as any`
- `Write a Zod schema for this object shape`
