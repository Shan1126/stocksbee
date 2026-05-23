# env.md — Environment Variables (attach when adding new config)

## Rules
- All env vars validated at startup — app will not boot if required vars missing
- Validation lives in `src/config/env.ts` using Zod
- Never hardcode values in source code
- Never commit `.env` — only `.env.example`

## Variable reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `NODE_ENV` | Yes | — | `development` or `production` |
| `PORT` | No | `4000` | HTTP server port |
| `MONGODB_URI` | Yes | — | Full MongoDB connection string |
| `JWT_SECRET` | Yes | — | Access token signing key (min 32 chars) |
| `JWT_REFRESH_SECRET` | Yes | — | Refresh token signing key (min 32 chars) |
| `JWT_EXPIRES_IN` | No | `15m` | Access token TTL |
| `JWT_REFRESH_EXPIRES_IN` | No | `7d` | Refresh token TTL |
| `CORS_ORIGIN` | Yes | — | Allowed frontend origin(s), comma-separated |

## Adding a new variable
1. Add to `src/config/env.ts` Zod schema
2. Export it from `env.ts`
3. Add to `.env.example` with placeholder + comment
4. Update this file

## .env.example template
```
NODE_ENV=development
PORT=4000
MONGODB_URI=mongodb://localhost:27017/[appname]
JWT_SECRET=change-me-to-a-random-32-char-string
JWT_REFRESH_SECRET=change-me-to-a-different-random-32-char-string
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:5173
```

## Secrets management (production)
- Use your hosting platform's secret manager (Railway, Render, AWS SSM)
- Rotate JWT secrets every 90 days
- Never log env vars — not even in debug mode
