# agents.md — How to Use Cursor AI (load every session)

## Mode guide

| Task | Use |
|------|-----|
| Create a new component from scratch | Composer (Cmd+I) |
| Refactor an existing file | Composer with file open |
| Quick rename / extract / type fix | Inline chat (Cmd+K) |
| Ask "why does this work?" | Chat panel |
| Add tests for existing component | Composer with test file open |
| Debug a specific error | Paste error into inline chat |

## Composer best practices
- Always paste the relevant section of `memory.md` at the top of a new session
- Attach `rules.md` when creating new components
- Attach `components.md` when working in the UI layer
- Attach `state.md` when touching Zustand or React Query
- Tell Cursor the file path you want created: "create this at src/components/features/UserCard.tsx"

## Inline chat (Cmd+K) sweet spot
- Extracting a block of JSX into a sub-component
- Adding a missing prop + its type
- Wrapping a value in useMemo/useCallback
- Converting a `.then()` chain to async/await
- Adding Tailwind responsive classes

## What NOT to ask Cursor to do without context
- "Build the whole auth flow" — break it into: login form → hook → API call → store update
- "Make this better" — be specific: "reduce re-renders in this component"
- "Fix my app" — paste the specific error and the specific file

## Review before accepting
Always check Cursor's output for:
- [ ] Correct file path
- [ ] No `any` types introduced
- [ ] No inline styles snuck in
- [ ] Imports are clean (no unused)
- [ ] Matches the response envelope in api.md
