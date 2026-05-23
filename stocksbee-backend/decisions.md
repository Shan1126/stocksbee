# decisions.md — Architectural Decisions (update when making arch choices)

## Template for each entry
```
### [Decision title]
**Date**: YYYY-MM-DD
**Status**: Accepted / Superseded by [link]
**Context**: Why did we need to make this decision?
**Decision**: What did we choose?
**Consequences**: What does this mean going forward?
```

---

### MongoDB over PostgreSQL
**Date**: [fill in]
**Status**: Accepted
**Context**: Data model has variable schema per [resource type]. Frequent iteration expected early.
**Decision**: Use MongoDB + Mongoose. Allows flexible schema evolution without migrations in early phase.
**Consequences**: No joins — must denormalize selectively or use `$lookup`. Revisit if reporting requirements grow.

---

### JWT stateless access tokens + DB-stored refresh tokens
**Date**: [fill in]
**Status**: Accepted
**Context**: Need auth that works across multiple server instances without sticky sessions.
**Decision**: Short-lived JWTs (15m) for access. Refresh tokens stored in DB so they can be revoked. httpOnly cookie for refresh token.
**Consequences**: Access tokens cannot be revoked before expiry — keep TTL short. Logout must clear both client cookie and DB record.

---

### Controller → Service split
**Date**: [fill in]
**Status**: Accepted
**Context**: Without a service layer, business logic accumulates in controllers, making testing hard.
**Decision**: Controllers handle only HTTP concerns (parse request, call service, send response). All business logic in services.
**Consequences**: More files, but each is smaller and testable in isolation.
