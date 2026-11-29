---
name: api-design-review
description: Reviews REST/JSON API designs for consistency, safety and evolvability. Use when designing endpoints, reviewing an OpenAPI spec, or before publishing an API.
---

# API design review

## Checklist
- **Resources and verbs**: nouns for resources, correct HTTP methods, no verbs in paths unless modeling an action.
- **Status codes**: 201 for creation, 204 for empty success, 400/422 validation, 401 vs 403 used correctly, 404, 409 conflict, 429 rate limit.
- **Errors**: one consistent error shape with a stable machine code and a human message.
- **Pagination**: cursor-based for large or changing sets; consistent parameter names; documented limits.
- **Idempotency**: PUT and DELETE idempotent; Idempotency-Key supported for payment-like POSTs.
- **Versioning**: a strategy exists before the first breaking change.
- **Auth**: scopes defined, object-level authorization on every resource.
- **Rate limiting and size limits**: documented and enforced.
- **Naming**: consistent casing, plural collection names, ISO 8601 timestamps in UTC.
- **Compatibility**: adding fields is safe; removing or retyping is breaking.

## Output
A prioritized list: blocking issues, recommended changes, nice-to-haves. For each, give the current design, the problem, and the exact replacement.
