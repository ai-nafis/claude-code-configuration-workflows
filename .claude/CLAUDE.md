# CLAUDE.md

This file contains universal coding standards for the project. All code contributions should follow these guidelines to ensure consistency, maintainability, and quality across the codebase.

---

## 1. Naming Conventions

Consistent naming makes code self-documenting and easier to navigate. Apply these rules uniformly across all languages used in the project.

@./standards/naming.md

### 1.1 Files and Directories

| Item | Convention | Example |
|------|-----------|---------|
| Source files | `kebab-case` | `user-auth.ts`, `config-loader.py` |
| Test files | `<name>.test.<ext>` or `<name>.spec.<ext>` | `user-auth.test.ts` |
| Configuration files | `kebab-case` or all lowercase | `claude-settings.json`, `.eslintrc` |
| Directories | `kebab-case` | `src/components/`, `utils/helpers/` |
| Markdown docs | `kebab-case` | `api-reference.md`, `contributing.md` |
| Environment files | `.env` pattern | `.env.example`, `.env.local` |

### 1.2 Identifiers

| Identifier Type | Convention | Example |
|----------------|-----------|---------|
| Variables / constants | `camelCase` | `userCount`, `maxRetries`, `apiBaseUrl` |
| Constants (module-level, immutable) | `UPPER_SNAKE_CASE` | `MAX_RETRY_ATTEMPTS`, `DEFAULT_TIMEOUT_MS` |
| Functions / methods | `camelCase` | `calculateTotal()`, `fetchUserData()` |
| Classes / interfaces / types | `PascalCase` | `UserService`, `ApiResponse`, `ConfigOptions` |
| React components | `PascalCase` | `UserProfile`, `NavigationBar` |
| Enum members | `PascalCase` (preferred) or `UPPER_SNAKE_CASE` | `Status.Active`, `HTTP_STATUS.OK` |
| Acronyms in names | Treat as a word, capitalize first letter only | `parseXml`, `loadHtml`, `ApiClient` |

### 1.3 Boolean and Predicate Naming

- Boolean variables and functions should read as assertions:
  - `isActive`, `hasPermission`, `canDelete`, `shouldRetry`, `wasSuccessful`
  - Avoid negated names like `isNotActive`, `noErrors` — use `isInactive`, `hasErrors`

### 1.4 Abbreviations and Acronyms

- Avoid abbreviations unless they are universally understood in the domain.
- Keep acronyms to 3–5 characters maximum; spell out longer ones.
- Example: `url` over `uri` when referring to web addresses; `id` is acceptable.

### 1.5 Temporary / Loop Variables

- Single-letter names are acceptable only in very short scopes (e.g., loop counters `i`, `j`, `k`).
- Prefer descriptive names even in short loops: `index`, `item`, `entry`, `key`, `value`.

---

## 2. Error Handling Patterns

Robust error handling prevents silent failures and makes debugging easier. Follow these patterns consistently.

### 2.1 General Principles

1. **Fail fast** — validate inputs early and throw/return errors immediately when preconditions are not met.
2. **Handle errors at the right abstraction level** — catch and handle errors where you have enough context to recover meaningfully; otherwise, let them propagate.
3. **Never swallow errors** — do not catch an error and do nothing with it. Always log, rethrow, or return a meaningful result.
4. **Provide context** — when wrapping or rethrowing errors, include relevant context (e.g., user ID, request ID, operation name).
5. **Distinguish operational vs. programmer errors** — operational errors (network failure, validation failure) are expected; programmer errors (bugs) should crash or be logged for fixing.

### 2.2 Throwing Errors

```typescript
// Good: descriptive error with context
throw new Error(`Failed to fetch user ${userId}: ${originalError.message}`);

// Good: use specific error types
throw new ValidationError('email', 'Email address is required');

// Avoid: generic errors without context
throw new Error('Something went wrong');
```

```python
# Good: specific exception with context
raise ValidationError(f"Email address is required for user {user_id}")

# Avoid: bare except or generic exception without context
except Exception:
    pass
```

### 2.3 Custom Error Classes

Define domain-specific error classes for common failure modes:

```typescript
// Base application error
class AppError extends Error {
  public readonly statusCode: number;
  public readonly isOperational: boolean;

  constructor(message: string, statusCode: number, isOperational = true) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = isOperational;
    Error.captureStackTrace(this, this.constructor);
  }
}

class ValidationError extends AppError {
  constructor(message: string) {
    super(message, 400);
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 404);
  }
}

class ExternalServiceError extends AppError {
  constructor(service: string, originalError: Error) {
    super(`External service ${service} failed: ${originalError.message}`, 502);
  }
}
```

### 2.4 Async / Promise Error Handling

- Always attach `.catch()` or use `try/catch` with `async/await`.
- Never leave unhandled promise rejections.
- Centralize unhandled rejection logging at the application entry point.

```typescript
// Good: async/await with try/catch
async function getUserProfile(userId: string) {
  try {
    const user = await userRepository.findById(userId);
    if (!user) {
      throw new NotFoundError('User');
    }
    return user;
  } catch (error) {
    if (error instanceof AppError) throw error;
    throw new ExternalServiceError('userRepository', error as Error);
  }
}
```

### 2.5 Error Logging

- Log errors with structured fields (error message, stack trace, request context).
- Include error code or type for programmatic handling.
- Do not log sensitive data (passwords, tokens, PII).

```typescript
logger.error('Failed to process payment', {
  error: error.message,
  stack: error.stack,
  orderId,
  userId,
  isOperational: error.isOperational,
});
```

### 2.6 Returning Errors (Result Pattern)

Where exceptions are not idiomatic (e.g., Go, Rust, or functional TypeScript), use explicit result types:

```typescript
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

async function safeFetch(url: string): Promise<Response | null> {
  try {
    const response = await fetch(url);
    return { ok: true, value: response };
  } catch (error) {
    return { ok: false, error: error as Error };
  }
}
```

---

## 3. Code Review Checklist

Use this checklist when reviewing pull requests. Every item should be verifiable before approving.

### 3.1 Functionality

- [ ] Does the code correctly implement the described feature or bug fix?
- [ ] Are all edge cases handled (empty inputs, null/undefined, missing data)?
- [ ] Is error handling complete and consistent with project standards?
- [ ] Are there any race conditions or concurrency issues?
- [ ] Does the code handle partial failures gracefully?

### 3.2 Readability and Maintainability

- [ ] Are variable, function, and class names descriptive and following naming conventions?
- [ ] Are functions small and focused on a single responsibility?
- [ ] Is there unnecessary duplication that should be refactored?
- [ ] Are magic numbers/strings replaced with named constants?
- [ ] Is the code easy to understand without extensive comments?

### 3.3 Testing

- [ ] Are there unit tests for new functions and logic?
- [ ] Are there tests for error paths and edge cases?
- [ ] Do tests use meaningful assertions and descriptive test names?
- [ ] Are mocks/stubs used appropriately (not over-mocking implementation details)?
- [ ] Do all existing tests still pass?

### 3.4 Security

- [ ] Is user input validated and sanitized?
- [ ] Are secrets and credentials kept out of the codebase (use environment variables)?
- [ ] Are SQL queries parameterized (no string concatenation for queries)?
- [ ] Is sensitive data excluded from logs and error messages?
- [ ] Are authentication and authorization checks in place where required?

### 3.5 Performance

- [ ] Are there N+1 query problems or unnecessary database calls?
- [ ] Are loops efficient (no nested loops where avoidable)?
- [ ] Are large data structures handled without excessive memory use?
- [ ] Is caching used appropriately where beneficial?

### 3.6 Documentation

- [ ] Are public APIs and complex logic documented with comments?
- [ ] Are new environment variables or configuration options documented?
- [ ] Is the README or relevant documentation updated if behavior changed?

### 3.7 Style and Consistency

- [ ] Does the code follow the project's formatting rules (linting, prettier)?
- [ ] Are imports organized and free of unused imports?
- [ ] Is the naming consistent with project conventions?

---

## 4. Additional Standards

### 4.1 Comments

- Write comments to explain **why**, not **what** (the code should explain what).
- Use TODO comments with an owner or ticket reference: `// TODO(nafis): refactor this after #123 is merged`.
- Remove commented-out code before committing.

### 4.2 Functions

- Prefer pure functions where possible (no side effects, same input → same output).
- Limit function parameters to 3 or fewer; use an options object for more.
- Early returns are preferred over deeply nested `if/else`.

### 4.3 Type Safety

- Use strict type checking in TypeScript (`strict: true` in `tsconfig.json`).
- Avoid `any`; use `unknown` for untyped data and narrow with type guards.
- Define interfaces/types for data shapes rather than inline object literals.

---

## 5. How to Use This File

- New contributors should read this file before making their first change.
- Reviewers should reference this checklist during code review.
- When in doubt, favor clarity over cleverness and consistency over personal preference.

If you propose a change to these standards, open a pull request updating this file with rationale.

---

*Maintained by the project team. Last updated: December 2026.*