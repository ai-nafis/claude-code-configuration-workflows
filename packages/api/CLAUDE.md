# CLAUDE.md — API Conventions

This file contains API-specific coding standards for the `/packages/api` directory. It supplements the project-level `.claude/CLAUDE.md` with conventions for REST endpoint design, request/response schemas, and API error handling.

All API endpoints must follow these guidelines to ensure consistency, discoverability, and maintainability across the service.

---

## 1. REST Endpoint Naming

### 1.1 Resource Naming

| Rule | Convention | Example |
|------|-----------|---------|
| Resource names | Use **nouns**, plural, kebab-case | `/users`, `/api-keys`, `/user-profiles` |
| Avoid verbs in resource paths | Nouns only; actions are HTTP methods | `GET /users` ✅ / `GET /getUsers` ❌ |
| Singular vs plural | Always use plural for collections | `/orders` not `/order` |
| Deep nesting | Max 2 levels deep; use query params beyond | `/users/{id}/orders` ✅ |

### 1.2 URL Structure

```
/api/v1/{resource}
          /{resource}/{id}
          /{resource}/{id}/{sub-resource}
/api/v1/users
/api/v1/users/123
/api/v1/users/123/orders
```

### 1.3 Query Parameters

- Use `camelCase` for query parameter names: `?pageSize=20&sortBy=createdAt`
- Boolean params: `?includeInactive=true&expand=address`
- Filtering: `?status=active&createdAfter=2024-01-01`
- Pagination: `?page=1&limit=50` or `?offset=0&limit=50`

### 1.4 Endpoint Examples by HTTP Method

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/users` | List users (supports filtering, pagination) |
| GET | `/api/v1/users/{id}` | Get a single user by ID |
| POST | `/api/v1/users` | Create a new user |
| PUT | `/api/v1/users/{id}` | Full update of a user |
| PATCH | `/api/v1/users/{id}` | Partial update of a user |
| DELETE | `/api/v1/users/{id}` | Delete a user |

### 1.5 Sub-resources

Use sub-resources only for strongly owned relationships:

```text
GET    /api/v1/users/{userId}/orders        # List a user's orders
POST   /api/v1/users/{userId}/orders        # Create an order for a user
GET    /api/v1/users/{userId}/orders/{id}   # Get a specific order
```

Avoid nesting deeper than 2 levels. For many-to-many or loosely related resources, use top-level endpoints with query parameters instead:

```text
✅ GET /api/v1/orders?userId=123
❌ GET /api/v1/users/123/orders/456/items/789

---

## 2. HTTP Methods & Status Codes

### 2.1 Method Semantics

| Method | Idempotent | Safe | Use Case |
|--------|-----------|------|----------|
| GET | ✅ | ✅ | Retrieve a resource or collection |
| POST | ❌ | ❌ | Create a resource; trigger an action |
| PUT | ✅ | ❌ | Full replacement of a resource |
| PATCH | ✅ | ❌ | Partial update of a resource |
| DELETE | ✅ | ❌ | Remove a resource |
| OPTIONS | ✅ | ✅ | CORS preflight / capability discovery |
| HEAD | ✅ | ✅ | Get headers only (no body) |

### 2.2 Status Codes

| Code | Meaning | When to Use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH, DELETE |
| 201 | Created | Successful POST (resource created) |
| 204 | No Content | Successful DELETE; PUT/PATCH with no body |
| 400 | Bad Request | Invalid request body, missing required fields |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate resource, state conflict |
| 422 | Unprocessable Entity | Validation errors (semantic issues) |
| 429 | Too Many Requests | Rate limiting |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Temporary overload or maintenance |

Never return 200 with an error in the body — use the appropriate 4xx/5xx code.

---

## 3. Request/Response Schema Requirements

### 3.1 Request Body Schema

All request bodies must be valid JSON with a defined schema:

```typescript
// Example: CreateUserRequest
interface CreateUserRequest {
  email: string;           // required, email format
  firstName: string;       // required, 1-100 chars
  lastName: string;        // required, 1-100 chars
  role?: 'admin' | 'user'; // optional, defaults to 'user'
  metadata?: Record<string, unknown>; // optional, arbitrary data
}
```

Rules:
- All required fields must be explicitly marked in the schema
- Optional fields must be clearly documented as optional
- Default values must be specified for optional fields with defaults
- No extra fields beyond the schema (strict mode where supported)

### 3.2 Response Body Schema

All successful responses must follow a consistent envelope format:

```typescript
interface ApiResponse<T> {
  data: T;
  meta?: {
    requestId: string;
    timestamp: string; // ISO 8601
    version: string;   // API version, e.g. "1.0"
  };
  links?: {
    self: string;
    related?: Record<string, string>;
  };
}
```

Example response:

```json
{
  "data": {
    "id": "usr_123",
    "email": "alice@example.com",
    "firstName": "Alice",
    "lastName": "Smith",
    "role": "user",
    "createdAt": "2024-01-15T10:30:00Z"
  },
  "meta": {
    "requestId": "req_abc123",
    "timestamp": "2024-01-15T10:30:01Z",
    "version": "1.0"
  },
  "links": {
    "self": "/api/v1/users/usr_123"
  }
}
```

For collections, use a wrapper with pagination metadata:

```typescript
interface PaginatedResponse<T> {
  data: T[];
  meta: {
    requestId: string;
    timestamp: string;
    version: string;
    pagination: {
      page: number;
      limit: number;
      total: number;
      totalPages: number;
    };
  };
  links: {
    self: string;
    next?: string;
    prev?: string;
  };
}
```

### 3.3 Field Naming in JSON

- Use `camelCase` for all JSON field names: `firstName`, `createdAt`, `apiKey`
- Use `id` for resource identifiers (not `ID`, `Id`, or `identifier`)
- Use ISO 8601 timestamps: `2024-01-15T10:30:00Z`
- Use strings for IDs (not integers) to support various ID formats (UUID, ULID, etc.)

### 3.4 Empty Responses

- 204 No Content: no body
- 200 OK with empty collection: `{"data": [], "meta": {...}}` — never return `null` for collections

---

## 4. Error Response Format

All error responses (4xx and 5xx) must follow a consistent format:

```typescript
interface ApiError {
  error: {
    code: string;           // machine-readable error code
    message: string;        // human-readable message
    details?: ValidationError[]; // for 400/422 validation errors
    requestId: string;      // for tracing
  };
}

interface ValidationError {
  field: string;            // field name that failed validation
  message: string;          // validation-specific message
  value?: unknown;          // the rejected value (optional, avoid PII)
}
```

Example error response:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address",
        "value": "not-an-email"
      },
      {
        "field": "firstName",
        "message": "Required field is missing"
      }
    ],
    "requestId": "req_abc123"
  }
}
```

Rules:
- Never expose stack traces, internal paths, or database errors to clients
- `code` values should be `UPPER_SNAKE_CASE` (e.g., `VALIDATION_ERROR`, `USER_NOT_FOUND`, `RATE_LIMITED`)
- Include `requestId` in every error response for debugging support

---

## 5. API Versioning

- Version in the URL path: `/api/v1/`, `/api/v2/`
- Only increment the major version for breaking changes
- Minor additions (new fields, new endpoints) do not require a version bump
- Deprecate old versions with a `Deprecation` header and sunset date
- Support at most 2 active versions simultaneously

---

## 6. Authentication & Authorization

- All endpoints require authentication unless explicitly marked public
- Use Bearer tokens in the `Authorization` header: `Authorization: Bearer <token>`
- API keys use the `X-API-Key` header
- Return 401 for missing/invalid credentials; 403 for insufficient permissions
- Do not include tokens or secrets in URLs, query parameters, or logs

---

## 7. Headers

### 7.1 Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type: application/json` | Yes (for POST/PUT/PATCH) | Request body format |
| `Authorization: Bearer <token>` | Yes (authenticated endpoints) | User authentication |
| `X-API-Key: <key>` | Yes (API key auth) | Service-to-service auth |
| `X-Request-ID: <uuid>` | Recommended | Client-generated for tracing |
| `Accept: application/json` | Recommended | Response format |

### 7.2 Response Headers

| Header | Description |
|--------|-------------|
| `X-Request-ID` | Echoed from request; server-generated if absent |
| `X-RateLimit-Limit` | Rate limit ceiling |
| `X-RateLimit-Remaining` | Remaining requests in current window |
| `X-RateLimit-Reset` | Unix timestamp when limit resets |
| `Deprecation` | Sunset date for deprecated API version |

---

## 8. Documentation Requirements

Every new or modified endpoint must include:

- [ ] HTTP method and path
- [ ] Description of what the endpoint does
- [ ] Request schema (required/optional fields, types, constraints)
- [ ] Response schema (success and error cases)
- [ ] Example request and response
- [ ] Authentication requirements
- [ ] Rate limits (if any)
- [ ] Possible error codes and when they occur

Endpoints should be documented in OpenAPI/Swagger format where available.

---

*Maintained by the API team. Last updated: December 2026.*
```