# testing.md — Backend Testing Guide (attach before writing tests)

## Stack
- **Unit tests**: Jest + ts-jest
- **Integration tests**: Supertest + in-memory MongoDB (mongodb-memory-server)
- **Mocking**: jest.mock() for Mongoose models in unit tests

## File naming
- Service test: `src/services/__tests__/user.service.test.ts`
- Route integration test: `src/routes/__tests__/users.test.ts`

## Unit test template (service)
```ts
import { getUserById } from '../user.service'
import { User } from '@/models/User'

jest.mock('@/models/User')

describe('getUserById', () => {
  it('returns user when found', async () => {
    const mockUser = { id: '1', email: 'shan@example.com', role: 'admin' }
    ;(User.findById as jest.Mock).mockReturnValue({ lean: () => mockUser })

    const result = await getUserById('1')
    expect(result).toEqual(mockUser)
  })

  it('throws 404 AppError when not found', async () => {
    ;(User.findById as jest.Mock).mockReturnValue({ lean: () => null })

    await expect(getUserById('bad-id')).rejects.toMatchObject({
      statusCode: 404,
      code: 'NOT_FOUND',
    })
  })
})
```

## Integration test template (route)
```ts
import request from 'supertest'
import app from '@/app'
import { generateTestToken } from '@/utils/test-helpers'

describe('GET /api/users/:id', () => {
  it('returns 401 without token', async () => {
    const res = await request(app).get('/api/users/1')
    expect(res.status).toBe(401)
  })

  it('returns user for valid id', async () => {
    const token = generateTestToken({ id: '1', role: 'admin' })
    const res = await request(app)
      .get('/api/users/1')
      .set('Authorization', `Bearer ${token}`)
    expect(res.status).toBe(200)
    expect(res.body.success).toBe(true)
  })
})
```

## What to test
| Layer | Test | Skip |
|-------|------|------|
| Services | Happy path, all error cases | Mongoose internals |
| Routes | Auth enforcement, response shape | Service internals |
| Models | Custom validators, virtuals | Mongoose built-ins |
| Middleware | authGuard logic, validate() | express internals |

## Coverage targets
- Services: 90%+ (this is where bugs live)
- Routes: auth + response shape only
- Controllers: covered by route tests
