# .claude/rules/testing.md

This file contains test-specific coding conventions for the project. It supplements the project-level `.claude/CLAUDE.md` with standards for test naming, assertion style, fixture usage, and test organization.

All tests must follow these guidelines to ensure consistency, readability, and maintainability across the test suite.

---

## 1. Test Naming Patterns

### 1.1 Test File Naming

| Convention | Example |
|------------|---------|
| Co-locate test files with source under `__tests__/` or `.test.` suffix | `src/utils/__tests__/helper.test.ts` or `src/utils/helper.test.ts` |
| Test file mirrors source file structure | `src/api/users.test.ts` tests `src/api/users.ts` |
| Integration tests under `__tests__/integration/` | `__tests__/integration/api.test.ts` |
| E2E tests under `__tests__/e2e/` | `__tests__/e2e/checkout.e2e.test.ts` |

### 1.2 Test Suite Naming (`describe` blocks)

Use descriptive, nested `describe` blocks that read as a sentence:

```typescript
// Good: clear hierarchy
describe('UserService', () => {
  describe('createUser', () => {
    describe('when email is already registered', () => {
      // ...
    });
  });
});

// Good: reads naturally
describe('GET /api/v1/users', () => {
  describe('with valid authentication', () => {
    // ...
  });
});
```

Rules:
- Top-level `describe` should match the module, class, or endpoint being tested
- Nested `describe` blocks describe the method/function and then the scenario
- Use `when` / `with` / `given` prefixes for scenario descriptions
- Avoid vague names like `describe('tests')` or `describe('edge cases')`

### 1.3 Test Case Naming (`it` / `test` blocks)

Test names should read as assertions and follow this pattern:

```
it('should <expected behavior> when <condition>', () => { ... });
```

| Style | Example |
|-------|---------|
| ✅ `it('should return 404 when user does not exist')` | ✅ |
| ✅ `it('should hash the password before saving')` | ✅ |
| ❌ `it('test create user')` | ❌ |
| ❌ `it('works correctly')` | ❌ |
| ❌ `it('should handle errors')` | ❌ (too vague) |

Rules:
- Start with `should` for behavior assertions
- Use `when` / `given` / `if` for preconditions
- Be specific about the expected outcome
- Avoid conjunctions like `and` — split into separate tests instead

### 1.4 Naming for Different Test Types

| Test Type | Pattern | Example |
|-----------|---------|---------|
| Unit | `should <outcome> when <condition>` | `should return total when items are provided` |
| Integration | `should <outcome> when <scenario>` | `should create user and return 201 when payload is valid` |
| E2E | `should <user goal>` | `should complete checkout when payment succeeds` |
| Bug regression | `should <fix> when <regression scenario>` | `should not duplicate email when retrying registration` |

---

## 2. Assertion Style

### 2.1 Assertion Library

Use the project's configured assertion library consistently (e.g., Jest `expect`, Vitest `expect`, or Chai). Do not mix assertion styles within a test file.

### 2.2 Preferred Assertion Patterns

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

### 2.3 Equality Assertions

| Scenario | Preferred | Avoid |
|----------|-----------|-------|
| Object deep equality | `toEqual()` | `toBe()` (reference equality) |
| Primitive equality | `toBe()` | `toEqual()` (unnecessary) |
| Array contents | `toEqual()` | checking `.length` only |
| Error thrown | `toThrow()` or `rejects.toThrow()` | try/catch with `fail()` |

### 2.4 Custom Matchers

If the project defines custom matchers, prefer them over inline logic:

```typescript
// ✅ Good: custom matcher
expect(response).toBeValidApiResponse();
expect(user).toHaveValidEmail();

// ❌ Avoid: inline validation logic
expect(response.status).toBe(200);
expect(response.data).toBeDefined();
expect(response.data.id).toBeDefined();
```

### 2.5 Snapshot Testing

- Use snapshots only for stable, serialized output (e.g., config files, API response shapes)
- Never snapshot objects containing timestamps, random IDs, or volatile data
- Review snapshot changes intentionally during code review
- Update snapshots with `--updateSnapshot` only when the change is expected

```typescript
// ✅ Good: snapshot for stable shape
expect(serializedConfig).toMatchSnapshot();

// ❌ Avoid: snapshot for volatile data
expect(response).toMatchSnapshot(); // response contains `timestamp` and `requestId`
```

---

## 3. Fixture Usage

### 3.1 Test Data / Fixtures

Define reusable test fixtures in a dedicated location:

```text
__tests__/
  fixtures/
    users.ts
    orders.ts
    products.ts
  helpers/
    db.ts
    server.ts
```

### 3.2 Fixture Design

```typescript
// ✅ Good: factory functions for test data
export const createUserFixture = (overrides: Partial<User> = {}): User => ({
  id: 'usr_123',
  email: 'alice@example.com',
  firstName: 'Alice',
  lastName: 'Smith',
  role: 'user',
  createdAt: '2024-01-15T10:30:00Z',
  ...overrides,
});

// ✅ Good: predefined fixtures for common scenarios
export const adminUser = createUserFixture({ role: 'admin', id: 'usr_admin' });
export const inactiveUser = createUserFixture({ email: 'inactive@example.com' });

// ❌ Avoid: hardcoded inline data in every test
const user = { id: 'usr_123', email: 'alice@example.com', ... }; // duplicated
```

Rules:
- Use factory functions with optional overrides rather than static objects
- Each fixture should represent one logical entity or scenario
- Fixtures should be deterministic (no random values, no `Date.now()`)
- Do not include secrets, PII, or real credentials in fixtures

### 3.3 Fixture Usage in Tests

```typescript
// ✅ Good: use fixture with overrides
const user = createUserFixture({ email: 'new@example.com' });
const result = await service.createUser(user);

// ✅ Good: use predefined fixture
const result = await service.getUser(adminUser.id);
```

### 3.4 Database Fixtures / Seed Data

For tests requiring database state:

- Seed only the data required for the specific test
- Clean up database state after each test (transactions, rollbacks, or teardown)
- Use in-memory databases or test containers where possible
- Never run tests against production or staging databases

```typescript
// ✅ Good: isolated database per test
beforeEach(async () => {
  await db.seed([createUserFixture()]);
});

afterEach(async () => {
  await db.cleanup();
});
```

---

## 4. Test Organization & Structure

### 4.1 AAA Pattern (Arrange, Act, Assert)

Structure every test using three clear phases:

```typescript
it('should return 201 when creating a valid user', async () => {
  // Arrange
  const input = createUserFixture({ email: 'new@example.com' });

  // Act
  const response = await request(app).post('/api/v1/users').send(input);

  // Assert
  expect(response.status).toBe(201);
  expect(response.body.data.email).toBe('new@example.com');
});
```

### 4.2 Test Isolation

- Each test must be independent — no test should rely on side effects from another
- Do not share mutable state between tests
- Use `beforeEach`/`afterEach` for setup/teardown, not `beforeAll`/`afterAll` for mutable state
- Mock external dependencies (HTTP clients, databases, third-party APIs)

### 4.3 Mocking

```typescript
// ✅ Good: mock at module boundary
jest.mock('../src/clients/emailClient', () => ({
  sendEmail: jest.fn(),
}));

// ✅ Good: reset mocks between tests
afterEach(() => {
  jest.clearAllMocks();
});

// ❌ Avoid: mocking internal implementation details
jest.spyOn(service, 'privateMethod'); // brittle
```

### 4.4 Async Tests

- Always return promises from async tests or use `async/await`
- Never use bare `done()` callbacks unless the library requires it
- Use `await expect(promise).resolves/rejects` for promise assertions

```typescript
// ✅ Good
it('should fetch user data', async () => {
  const result = await service.getUser('usr_123');
  expect(result).toEqual(expectedUser);
});

// ✅ Good
it('should handle service errors', async () => {
  await expect(service.getUser('nonexistent')).rejects.toThrow(NotFoundError);
});
```

---

## 5. Coverage & Quality Standards

### 5.1 Coverage Targets

| Metric | Minimum Target |
|--------|---------------|
| Line coverage | 80% |
| Branch coverage | 75% |
| Function coverage | 90% |

### 5.2 What to Test

- [ ] Happy path for every public function/endpoint
- [ ] Error paths (validation errors, not found, unauthorized)
- [ ] Edge cases (empty arrays, null/undefined, boundary values)
- [ ] Concurrent or race-condition scenarios where applicable

### 5.3 What Not to Test

- [ ] Third-party library internals
- [ ] Trivial getters/setters without logic
- [ ] Implementation details that change frequently
- [ ] Code covered by integration/E2E tests (avoid duplication)

---

## 6. Test Checklist

Use this before submitting a PR with tests:

- [ ] Test file follows naming convention (`.test.ts` or `__tests__/`)
- [ ] `describe` blocks are nested logically
- [ ] Test names start with `should` and describe expected behavior
- [ ] Tests follow AAA pattern (Arrange, Act, Assert)
- [ ] Assertions are specific (`toEqual`, `toBe`, `toHaveBeenCalledWith`)
- [ ] No loose assertions (`toBeDefined`, `toBeTruthy`)
- [ ] Fixtures used from shared location, not hardcoded inline
- [ ] Mocks are reset between tests
- [ ] Async tests properly await promises
- [ ] Database state is cleaned up after each test
- [ ] No snapshot tests for volatile data
- [ ] New tests pass and existing tests still pass

---

*Maintained by the engineering team. Last updated: December 2026.*