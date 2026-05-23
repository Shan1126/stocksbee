# rules.md — Backend Code Rules (load every session)

## File & folder structure
```
src/
  config/         # DB connection, env validation, constants
  middleware/     # Express middleware (auth, validation, error handler)
  models/         # Mongoose models (one file per model)
  routes/         # Express routers (one file per resource)
  controllers/    # Request handlers (thin — delegate to services)
  services/       # Business logic (no Express objects here)
  utils/          # Pure helper functions
  types/          # Shared TypeScript interfaces
  app.ts          # Express app setup (no listen())
  server.ts       # Entry point (listen + DB connect)
```

## Response envelope (always use this shape)
```json
{ "success": true,  "data": { ... } }
{ "success": false, "error": { "code": "VALIDATION_ERROR", "message": "..." } }
```

## Async / error rules
- All route handlers wrapped in `asyncHandler()` utility — no try/catch in controllers
- Services throw typed errors, controllers never catch (let the global handler do it)
- Never use callbacks — async/await only
- No `.then()` chains

## Controller rules (thin)
```ts
// ✅ Right — controller only handles HTTP concerns
export const getUser = asyncHandler(async (req, res) => {
  const user = await userService.getById(req.params.id)
  res.json({ success: true, data: user })
})

// ❌ Wrong — business logic in controller
export const getUser = asyncHandler(async (req, res) => {
  const user = await User.findById(req.params.id).populate('org')
  if (!user) throw new AppError('Not found', 404)
  res.json({ success: true, data: user })
})
```

## Naming conventions
- Routes: plural nouns (`/users`, `/orders`)
- Controllers: verb + noun (`getUser`, `createOrder`, `deleteProject`)
- Services: same as controllers
- Models: singular PascalCase (`User`, `Order`)
- Middleware files: kebab-case (`auth-guard.ts`, `validate-body.ts`)

## TypeScript rules
- No `any` — define interfaces for req.body, req.params, req.query
- Extend Express Request type for auth user: `req.user: AuthUser`
- All service functions have explicit return types

## Do / don't
| Do | Don't |
|----|-------|
| Validate at the route level with Zod | Trust req.body without validation |
| Log errors with structured logger | `console.log` in production code |
| Use environment variables for all secrets | Hardcode any credentials |
| Return 201 for POST, 204 for DELETE | Use 200 for everything |
| Use `lean()` on Mongoose reads | Return full Mongoose documents to client |
