# agents.md — How to Use Cursor AI — Backend (load every session)

## Mode guide

| Task | Use |
|------|-----|
| Create a new route + controller + service | Composer (Cmd+I) |
| Add a new field to a Mongoose schema | Inline chat (Cmd+K) |
| Write tests for a service function | Composer with test file open |
| Debug a specific error / stack trace | Paste into inline chat |
| Design a new schema from scratch | Chat panel first, then Composer |
| Refactor a service function | Composer with file open |

## Composer best practices
- Start each session: paste `memory.md` + `rules.md` into Composer context
- Attach `routes.md` when creating a new endpoint
- Attach `database.md` when modifying schemas
- Attach `auth.md` when touching middleware or protected routes
- Attach `api.md` when the endpoint shape must match the frontend contract
- Tell Cursor the target file path explicitly

## What NOT to ask without context
- "Add auth to my app" — break into: JWT middleware → auth routes → token refresh
- "Optimize my database" — be specific: "add an index for queries filtering by [field]"
- "Fix my API" — paste the exact error + the route file + the service file

## Review checklist before accepting output
- [ ] Response uses the standard envelope `{ success, data }` or `{ success, error }`
- [ ] No business logic in the controller
- [ ] No `any` types
- [ ] Mongoose queries use `.lean()` for reads
- [ ] New routes registered in `app.ts`
- [ ] Sensitive data (passwords, tokens) not returned in response
