# auth.md — Authentication Guide (load when touching auth)

## Token strategy
- **Access token**: short-lived (15 min), sent in `Authorization: Bearer <token>` header
- **Refresh token**: long-lived (7 days), stored in httpOnly cookie
- Access token is stateless (JWT) — no DB lookup on every request
- Refresh token is stored in DB for revocation support

## Middleware

```ts
// src/middleware/auth-guard.ts

export const authGuard = asyncHandler(async (req: Request, res, next) => {
  const token = req.headers.authorization?.split(' ')[1]
  if (!token) throw new AppError('Unauthorized', 401, 'UNAUTHORIZED')

  const payload = jwt.verify(token, env.JWT_SECRET) as JwtPayload
  req.user = { id: payload.sub, role: payload.role }
  next()
})

export const requireRole = (...roles: Role[]) =>
  asyncHandler(async (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      throw new AppError('Forbidden', 403, 'FORBIDDEN')
    }
    next()
  })
```

## Auth routes
```
POST /auth/login          → validate credentials → return access token + set refresh cookie
POST /auth/refresh        → validate refresh cookie → return new access token
POST /auth/logout         → clear refresh cookie + invalidate refresh token in DB
```

## Password handling
- Never store plain passwords — always bcrypt hash (rounds: 12)
- `passwordHash` field has `select: false` in schema — must be explicitly selected
- Compare: `bcrypt.compare(plainPassword, user.passwordHash)`

## What NOT to do
- Never put auth logic in controllers — only in middleware
- Never return `passwordHash` in any response
- Never store access tokens server-side
- Never accept tokens from query params — header only
- Never sign tokens with a hardcoded secret — always from env
