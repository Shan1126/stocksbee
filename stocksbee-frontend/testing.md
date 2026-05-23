# testing.md — Frontend Testing Guide (attach before writing tests)

## Stack
- **Unit / integration**: Vitest + React Testing Library
- **API mocking**: MSW (Mock Service Worker)
- **Hook testing**: @testing-library/react `renderHook`
- **E2E** (optional): Playwright

## File naming
- Component test: `UserCard.test.tsx` (same folder as component)
- Hook test: `useUsers.test.ts`
- MSW handlers: `src/mocks/handlers.ts`

## What to test

| Type | Test | Don't test |
|------|------|------------|
| Components | Renders, user interactions, conditional UI | Implementation details |
| Hooks | Return values, state changes, side effects | Internals |
| API functions | Request shape, error handling | Third-party libs |

## Component test template
```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import { server } from '@/mocks/server'
import { http, HttpResponse } from 'msw'
import { UserCard } from './UserCard'

describe('UserCard', () => {
  it('renders user name', () => {
    render(<UserCard userId="1" name="Shan" role="admin" />)
    expect(screen.getByText('Shan')).toBeInTheDocument()
  })

  it('shows loading state', () => {
    // ...
  })

  it('calls onEdit with correct id when edit clicked', async () => {
    const onEdit = vi.fn()
    render(<UserCard userId="1" name="Shan" role="admin" onEdit={onEdit} />)
    fireEvent.click(screen.getByRole('button', { name: /edit/i }))
    expect(onEdit).toHaveBeenCalledWith('1')
  })
})
```

## MSW handler pattern
```ts
// src/mocks/handlers.ts
export const handlers = [
  http.get('/api/users', () =>
    HttpResponse.json({ success: true, data: [mockUser] })
  ),
  http.post('/api/users', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ success: true, data: { ...mockUser, ...body } }, { status: 201 })
  }),
]
```

## Coverage targets
- UI components: smoke test + key interactions
- Custom hooks: happy path + error path
- API functions: not required (covered by integration tests)
- Skip: third-party wrappers, pure CSS
