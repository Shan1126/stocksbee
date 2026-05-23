# prompts.md — Reusable Cursor Prompts (Backend)

---

## New CRUD endpoint

```
Create a complete CRUD endpoint for [Resource]. Files to create:
- src/routes/[resource].ts  — GET list, GET :id, POST, PATCH :id, DELETE :id
- src/controllers/[resource].ts  — thin handlers, use asyncHandler wrapper
- src/services/[resource].ts  — all business logic and Mongoose queries
- src/models/[Resource].ts  — Mongoose schema with timestamps

All routes protected by authGuard. POST and DELETE require requireRole('admin').
Response envelope: { success: true, data: ... }. Errors throw AppError.
Register the router in src/app.ts.
```

---

## New Mongoose model

```
Create a Mongoose model for [Resource] in src/models/[Resource].ts.
Fields: [list fields with types and constraints].
Include: timestamps: true, lean-friendly toJSON, indexes for [fields used in queries].
Soft delete pattern: isActive boolean, default true.
Export the model and the IResource TypeScript interface.
```

---

## Add validation to a route

```
Add Zod request body validation to the [POST/PATCH] [route] handler.
Create the schema in src/types/[resource].schema.ts.
Fields: [list fields, required vs optional, constraints].
Infer the TypeScript type from the schema.
Use the existing validate() middleware — add it before the controller in the route.
```

---

## Auth middleware on a route

```
Add authentication to the [route]. Apply authGuard to all methods.
Apply requireRole('[role]') to [specific methods].
Ensure req.user is typed as AuthUser in the controller.
Do not put any auth logic inside the controller itself.
```

---

## Service function

```
Write a service function in src/services/[resource].ts called [functionName].
It should: [describe what it does].
Use Mongoose with .lean() for reads.
Throw AppError with appropriate status and code for: not found, conflict, forbidden.
Return type: Promise<[ReturnType]>.
```

---

## Refactor controller → service

```
The controller at src/controllers/[resource].ts has business logic in it.
Extract all Mongoose queries and business rules into src/services/[resource].ts.
The controller should only: extract req params → call service → send response.
Do not change any behavior.
```

---

## Add pagination to a list endpoint

```
Add cursor-based pagination to the GET /[resource] endpoint.
Accept query params: page (default 1), limit (default 20, max 100).
Return meta: { total, page, limit, totalPages } alongside data array.
Use mongoose-paginate-v2 plugin on the model.
```

---

## Write tests for a service

```
Write Jest unit tests for src/services/[resource].ts.
Mock the Mongoose model using jest.mock().
Test cases:
1. Happy path — returns expected data
2. Not found — throws AppError with 404
3. Conflict — throws AppError with 409 (if applicable)
4. Unexpected DB error — re-throws
Use describe/it blocks, arrange-act-assert pattern.
```

---

## Environment variable

```
Add a new environment variable [VAR_NAME] to the project.
1. Add to src/config/env.ts Zod schema (required or optional with default)
2. Export from env.ts
3. Add to .env.example with a placeholder value and comment
4. Document in env.md
```

---

## Quick inline chat prompts (Cmd+K)

- `Wrap this handler in asyncHandler()`
- `Add .lean() to this Mongoose query`
- `Throw AppError for the not-found case`
- `Add index for [field] to this schema`
- `Return 201 status with the created document`
- `Strip [field] from the response before sending`
- `Add select: false to this schema field`
