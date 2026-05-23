# context.md — Backend Architecture Map (update as project grows)

## Request lifecycle
```
HTTP request
  → app.ts (global middleware: cors, helmet, json parser, request logger)
  → routes/[resource].ts (Zod validation middleware → auth guard → controller)
  → controllers/[resource].ts (extract params → call service → send response)
  → services/[resource].ts (business logic → Mongoose queries)
  → MongoDB
```

## Route map
| Method | Path | Auth | Controller |
|--------|------|------|------------|
| POST | /auth/login | No | authController.login |
| POST | /auth/refresh | No | authController.refresh |
| GET | /users | Admin | userController.list |
| GET | /users/:id | Yes | userController.getById |
| POST | /users | Admin | userController.create |
| PATCH | /users/:id | Yes | userController.update |
| DELETE | /users/:id | Admin | userController.delete |

## Middleware chain order (app.ts)
1. `helmet()` — security headers
2. `cors(corsOptions)` — CORS
3. `express.json()` — body parser
4. `requestLogger` — structured logging
5. Routes mounted
6. `notFoundHandler` — 404
7. `globalErrorHandler` — catches all thrown errors

## Auth middleware
- `authGuard` — verifies JWT, attaches `req.user`
- `requireRole('admin')` — checks `req.user.role`
- Both live in `src/middleware/auth-guard.ts`

## Environment variables
Validated at startup via Zod in `src/config/env.ts`. App will not start if any required var is missing.

| Variable | Required | Description |
|----------|----------|-------------|
| `PORT` | No (default 4000) | HTTP server port |
| `MONGODB_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Access token signing key |
| `JWT_REFRESH_SECRET` | Yes | Refresh token signing key |
| `JWT_EXPIRES_IN` | No (default 15m) | Access token TTL |
| `NODE_ENV` | Yes | development / production |
