---
name: api-design
description: Expert REST API design patterns, documentation standards, versioning strategies, authentication approaches, and API best practices for building scalable, maintainable web services.
---

# API Design Expert

World-class API design patterns and best practices for building robust, scalable web services.

## Core REST API Principles

### Resource-Oriented Design
```
Good:
GET    /users/:id
POST   /users
PATCH  /users/:id
DELETE /users/:id

GET    /users/:id/posts
POST   /users/:id/posts

Avoid:
GET /getUser/:id
POST /createUser
POST /deleteUser
```

### HTTP Methods
- **GET**: Retrieve resource(s) - idempotent, cacheable
- **POST**: Create new resource - not idempotent
- **PUT**: Replace entire resource - idempotent
- **PATCH**: Partial update - idempotent
- **DELETE**: Remove resource - idempotent

### HTTP Status Codes
```
200 OK              - Successful GET, PATCH, PUT
201 Created         - Successful POST
204 No Content      - Successful DELETE
400 Bad Request     - Invalid input
401 Unauthorized    - Missing/invalid auth
403 Forbidden       - Authenticated but no permission
404 Not Found       - Resource doesn't exist
409 Conflict        - Duplicate/constraint violation
422 Unprocessable   - Validation errors
429 Too Many Req    - Rate limit exceeded
500 Server Error    - Unexpected server failure
503 Unavailable     - Temporary downtime
```

## Request/Response Patterns

### Pagination
```json
GET /users?page=2&limit=20

Response:
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 156,
    "pages": 8,
    "has_next": true,
    "has_prev": true
  }
}
```

### Filtering & Sorting
```
GET /posts?status=published&author_id=123&sort=-created_at,title
```

### Error Responses
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      },
      {
        "field": "age",
        "message": "Must be 18 or older"
      }
    ],
    "request_id": "req_abc123"
  }
}
```

### Success Responses
```json
POST /users
{
  "data": {
    "id": "user_abc123",
    "email": "user@example.com",
    "created_at": "2025-01-03T12:00:00Z"
  }
}

GET /users
{
  "data": [
    { "id": "user_1", ... },
    { "id": "user_2", ... }
  ],
  "pagination": { ... }
}
```

## Authentication Patterns

### JWT Bearer Token
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

Pros: Stateless, scalable
Cons: Can't invalidate before expiry
Use: SPAs, mobile apps, microservices
```

### API Key
```
Authorization: Bearer sk_live_abc123...
X-API-Key: sk_live_abc123...

Pros: Simple, good for server-to-server
Cons: Long-lived credentials
Use: Service integrations, webhooks
```

### Session Cookie
```
Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict

Pros: Secure, can invalidate
Cons: Not stateless, CSRF considerations
Use: Traditional web apps
```

## Versioning Strategies

### URL Path (Recommended)
```
/v1/users
/v2/users

Pros: Clear, explicit, easy routing
Cons: Multiple endpoints to maintain
```

### Header
```
Accept: application/vnd.myapi.v2+json
API-Version: 2

Pros: Clean URLs
Cons: Less discoverable
```

### Query Parameter
```
/users?version=2

Pros: Flexible
Cons: Can be overlooked
```

## Rate Limiting

### Response Headers
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 456
X-RateLimit-Reset: 1640995200
Retry-After: 3600
```

### Common Strategies
- **Fixed Window**: 1000 requests per hour
- **Sliding Window**: Rolling 1-hour window
- **Token Bucket**: Burst allowance + sustained rate
- **Per-User**: Different limits by plan/role

## Advanced Patterns

### Batch Operations
```json
POST /batch
{
  "operations": [
    {
      "method": "POST",
      "path": "/users",
      "body": { ... }
    },
    {
      "method": "DELETE",
      "path": "/users/123"
    }
  ]
}
```

### Webhooks
```json
POST https://customer-url.com/webhook
X-Webhook-Signature: sha256=abc123...

{
  "event": "user.created",
  "data": { ... },
  "timestamp": "2025-01-03T12:00:00Z"
}
```

### Long-Running Operations
```json
POST /exports
Response: 202 Accepted
{
  "job_id": "job_abc123",
  "status": "processing",
  "status_url": "/jobs/job_abc123"
}

GET /jobs/job_abc123
{
  "status": "completed",
  "result_url": "/exports/export_xyz789"
}
```

## Documentation Standards

### OpenAPI/Swagger Essentials
```yaml
openapi: 3.0.0
info:
  title: My API
  version: 1.0.0
paths:
  /users:
    get:
      summary: List users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserList'
```

### What to Document
- Authentication requirements
- Rate limits
- Request/response examples
- Error codes and meanings
- Webhook payloads
- Changelog/migration guides

## Security Best Practices

### Input Validation
- Validate all input server-side
- Use allowlists over blocklists
- Sanitize for SQL injection, XSS
- Enforce size limits

### Authentication/Authorization
- Use HTTPS everywhere
- Implement rate limiting
- Hash API keys/tokens
- Scope tokens to minimum permissions
- Rotate credentials regularly

### Data Protection
- Don't expose internal IDs (use UUIDs)
- Sanitize error messages (no stack traces)
- Log security events
- Implement CORS properly
```javascript
// Good CORS
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true

// Bad CORS
Access-Control-Allow-Origin: *
```

## Performance Optimization

### Caching Headers
```
Cache-Control: public, max-age=3600
ETag: "abc123"
Last-Modified: Wed, 03 Jan 2025 12:00:00 GMT
```

### Conditional Requests
```
GET /users/123
If-None-Match: "abc123"

Response: 304 Not Modified (if unchanged)
```

### Compression
```
Accept-Encoding: gzip, br
Content-Encoding: gzip
```

### Field Selection
```
GET /users/123?fields=id,email,name
```

## Common Mistakes to Avoid

1. **Using GET for mutations** - Use POST/PATCH/DELETE
2. **Inconsistent naming** - Pick camelCase or snake_case, stick to it
3. **Not versioning** - Add from day one
4. **Poor error messages** - Be specific, actionable
5. **No rate limiting** - Always implement
6. **Exposing internal structure** - Abstract DB schema
7. **No pagination** - Default limits on collections
8. **Ignoring idempotency** - Critical for reliability

## Testing APIs

### What to Test
- Happy path responses
- Validation errors (400, 422)
- Authentication failures (401)
- Authorization failures (403)
- Not found errors (404)
- Rate limiting (429)
- Idempotency of PUT/PATCH/DELETE

### Tools
- Postman/Insomnia (manual testing)
- Jest/Vitest (unit tests)
- Supertest (integration tests)
- k6/Artillery (load testing)

## API Design Checklist

- [ ] RESTful resource design
- [ ] Appropriate HTTP methods
- [ ] Consistent status codes
- [ ] Pagination on collections
- [ ] Filtering and sorting
- [ ] Standardized error format
- [ ] Authentication implemented
- [ ] Authorization enforced
- [ ] Rate limiting enabled
- [ ] Versioning strategy
- [ ] Input validation
- [ ] HTTPS only
- [ ] CORS configured
- [ ] Documentation complete
- [ ] Tests written
- [ ] Monitoring/logging setup

---

Use this skill to design APIs that are:
- **Intuitive** - Follows REST conventions
- **Consistent** - Predictable patterns
- **Documented** - Clear, comprehensive docs
- **Secure** - Auth, validation, rate limiting
- **Performant** - Caching, pagination, compression
- **Maintainable** - Versioned, tested, monitored
