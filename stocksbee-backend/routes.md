# routes.md — Express Route Conventions (load when building endpoints)

## Route file template
```ts
// src/routes/users.ts
import { Router } from 'express'
import { authGuard, requireRole } from '@/middleware/auth-guard'
import { validate } from '@/middleware/validate'
import { createUserSchema, updateUserSchema } from '@/types/user.schema'
import * as userController from '@/controllers/user'

const router = Router()

router.get('/',        authGuard, requireRole('admin'), userController.list)
router.get('/:id',    authGuard, userController.getById)
router.post('/',      authGuard, requireRole('admin'), validate(createUserSchema), userController.create)
router.patch('/:id',  authGuard, validate(updateUserSchema), userController.update)
router.delete('/:id', authGuard, requireRole('admin'), userController.delete)

export default router
```

## Response conventions
```ts
// 200 — success with data
res.json({ success: true, data: user })

// 200 — list with pagination
res.json({ success: true, data: users, meta: { total, page, limit } })

// 201 — resource created
res.status(201).json({ success: true, data: newUser })

// 204 — deleted (no body)
res.status(204).send()

// Error — thrown from service, caught by globalErrorHandler
throw new AppError('User not found', 404, 'USER_NOT_FOUND')
```

## Zod validation middleware
```ts
// src/middleware/validate.ts
export const validate = (schema: ZodSchema) =>
  (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body)
    if (!result.success) {
      throw new AppError('Validation failed', 400, 'VALIDATION_ERROR', result.error.flatten())
    }
    req.body = result.data
    next()
  }
```

## asyncHandler utility
```ts
// src/utils/async-handler.ts
export const asyncHandler = (fn: RequestHandler): RequestHandler =>
  (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next)
```

## Error codes reference
| Code | HTTP | Meaning |
|------|------|---------|
| `VALIDATION_ERROR` | 400 | Zod schema failed |
| `UNAUTHORIZED` | 401 | No / invalid token |
| `FORBIDDEN` | 403 | Insufficient role |
| `NOT_FOUND` | 404 | Resource doesn't exist |
| `CONFLICT` | 409 | Duplicate (e.g. email) |
| `INTERNAL_ERROR` | 500 | Unhandled exception |
