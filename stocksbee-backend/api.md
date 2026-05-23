# api.md — API Contract (source of truth for frontend ↔ backend)

## Base URL
- Dev: `http://localhost:4000/api`
- Prod: `https://[your-domain]/api`

## Standard response shapes

### Success (single)
```json
{ "success": true, "data": { "id": "...", "email": "..." } }
```

### Success (list)
```json
{
  "success": true,
  "data": [ { "id": "...", "email": "..." } ],
  "meta": { "total": 42, "page": 1, "limit": 20 }
}
```

### Error
```json
{ "success": false, "error": { "code": "NOT_FOUND", "message": "User not found" } }
```

## Auth endpoints
| Method | Path | Body | Response |
|--------|------|------|----------|
| POST | /auth/login | `{ email, password }` | `{ data: { accessToken, user } }` |
| POST | /auth/refresh | — (cookie) | `{ data: { accessToken } }` |
| POST | /auth/logout | — | 204 |

## User endpoints
| Method | Path | Auth | Body | Response |
|--------|------|------|------|----------|
| GET | /users | Admin | — | List + meta |
| GET | /users/:id | Yes | — | Single user |
| POST | /users | Admin | `{ email, password, role }` | 201 + user |
| PATCH | /users/:id | Yes | Partial user fields | Updated user |
| DELETE | /users/:id | Admin | — | 204 |

## User object shape
```ts
{
  id: string
  email: string
  role: 'admin' | 'member'
  isActive: boolean
  createdAt: string  // ISO 8601
  updatedAt: string
}
```
