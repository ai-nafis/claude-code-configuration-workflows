---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
  - "**/*.spec.ts"
---

# Test Conventions

This file defines test conventions for files matching the paths in the frontmatter above.

## Naming

### Test File Naming

| Pattern | Example |
|---------|---------|
| `**/*.test.ts` | `user-service.test.ts` |
| `**/*.test.tsx` | `user-profile.test.tsx` |
| `**/*.spec.ts` | `api-client.spec.ts` |

### Test Suite Naming (`describe` blocks)

- Top-level `describe` should match the module, class, or component under test
- Nest `describe` blocks to describe the method/function and then the scenario
- Use `when` / `with` / `given` prefixes for scenario descriptions

```typescript
describe('UserService', () => {
  describe('createUser', () => {
    describe('when email is already registered', () => {
      // ...
    });
  });
});
```

### Test Case Naming (`it` / `test` blocks)

Follow the pattern: `it('should <expected behavior> when <condition>', () => { ... })`

| ✅ Good | ❌ Avoid |
|---------|----------|
| `should return 404 when user does not exist` | `test create user` |
| `should hash the password before saving` | `works correctly` |
| `should validate pageSize when value is negative` | `should handle errors` |

Rules:
- Start with `should` for behavior assertions
- Use `when` / `given` / `if` for preconditions
- Be specific about the expected outcome
- Avoid conjunctions like `and` — split into separate tests instead

---

## Assertions

### Preferred Assertion Style

Use the project's configured assertion library consistently. Do not mix styles within a test file.

```typescript
// ✅ Good: specific, readable assertions
expect(result).toEqual({ id: 'usr_123', email: 'alice@example.com' });
expect(result.status).toBe(201);
expect(err).toBeInstanceOf(ValidationError);
expect(err.message).toContain('email');
expect(mockFn).toHaveBeenCalledTimes(1);
expect(mockFn).toHaveBeenCalledWith({ id: 'usr_123' });

// ✅ Good: async error assertions
await expect(promise).rejects.toThrow(NotFoundError);
await expect(promise).rejects.toMatchObject({ code: 'USER_NOT_FOUND' });

// ❌ Avoid: overly loose assertions
expect(result).toBeDefined();
expect(result).toBeTruthy();
expect(result.length).toBeGreaterThan(0);

// ❌ Avoid: asserting implementation details
expect(privateMethod).toHaveBeenCalled();
expect(internalCounter).toBe(3);
```

### Equality Assertions

| Scenario | Preferred | Avoid |
|----------|-----------|-------|
| Object deep equality | `toEqual()` | `toBe()` (reference equality) |
| Primitive equality | `toBe()` | `toEqual()` (unnecessary) |
| Array contents | `toEqual()` | checking `.length` only |
| Error thrown | `toThrow()` or `rejects.toThrow()` | try/catch with `fail()` |

### Custom Matchers

Prefer custom matchers over inline validation logic when available:

```typescript
// ✅ Good: custom matcher
expect(response).toBeValidApiResponse();
expect(user).toHaveValidEmail();

// ❌ Avoid: inline validation logic
expect(response.status).toBe(200);
expect(response.data).toBeDefined();
expect(response.data.id).toBeDefined();
```

---

## Mocking Patterns

### Module-Level Mocking

Mock at module boundaries, not internal implementation details:

```typescript
// ✅ Good: mock at module boundary
jest.mock('../src/clients/emailClient', () => ({
  sendEmail: jest.fn(),
}));
```

### Mock Reset Between Tests

Always reset mocks between tests to ensure isolation:

```typescript
afterEach(() => {
  jest.clearAllMocks();
});
```

### Avoid

- Mocking private/internal methods directly (`jest.spyOn(service, 'privateMethod')`)
- Sharing mock state across tests without reset

### Async Mocking

Use `resolves` / `rejects` for promise assertions:

```typescript
// ✅ Good
await expect(service.getUser('usr_123')).resolves.toEqual(expectedUser);
await expect(service.getUser('nonexistent')).rejects.toThrow(NotFoundError);
```