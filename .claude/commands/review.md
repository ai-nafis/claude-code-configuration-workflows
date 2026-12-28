# /review — Team Code Review Command

This command runs a structured team code review against the project's coding standards defined in `.claude/CLAUDE.md` and `.claude/rules/testing.md`.

## Usage

```
/review
```

When invoked, this command walks through the following checklist sections:

1. Functionality
2. Readability and Maintainability
3. Testing
4. Security
5. Performance
6. Documentation
7. Style and Consistency

---

## 1. Functionality

- [ ] Does the code correctly implement the described feature or bug fix?
- [ ] Are all edge cases handled (empty inputs, null/undefined, missing data)?
- [ ] Is error handling complete and consistent with project standards?
- [ ] Are there any race conditions or concurrency issues?
- [ ] Does the code handle partial failures gracefully?

---

## 2. Readability and Maintainability

- [ ] Are variable, function, and class names descriptive and following naming conventions?
- [ ] Are functions small and focused on a single responsibility?
- [ ] Is there unnecessary duplication that should be refactored?
- [ ] Are magic numbers/strings replaced with named constants?
- [ ] Is the code easy to understand without extensive comments?

---

## 3. Testing

- [ ] Are there unit tests for new functions and logic?
- [ ] Are there tests for error paths and edge cases?
- [ ] Do tests use meaningful assertions and descriptive test names?
- [ ] Are mocks/stubs used appropriately (not over-mocking implementation details)?
- [ ] Do all existing tests still pass?

---

## 4. Security

- [ ] Is user input validated and sanitized?
- [ ] Are secrets and credentials kept out of the codebase (use environment variables)?
- [ ] Are SQL queries parameterized (no string concatenation for queries)?
- [ ] Is sensitive data excluded from logs and error messages?
- [ ] Are authentication and authorization checks in place where required?

---

## 5. Performance

- [ ] Are there N+1 query problems or unnecessary database calls?
- [ ] Are loops efficient (no nested loops where avoidable)?
- [ ] Are large data structures handled without excessive memory use?
- [ ] Is caching used appropriately where beneficial?

---

## 6. Documentation

- [ ] Are public APIs and complex logic documented with comments?
- [ ] Are new environment variables or configuration options documented?
- [ ] Is the README or relevant documentation updated if behavior changed?

---

## 7. Style and Consistency

- [ ] Does the code follow the project's formatting rules (linting, prettier)?
- [ ] Are imports organized and free of unused imports?
- [ ] Is the naming consistent with project conventions?
- [ ] Does the code reference the project's shared standards (e.g., `@./standards/naming.md`)?

---

## Review Outcome

After completing the checklist, provide one of the following verdicts:

- **Approved** — All items checked, no blocking issues.
- **Approved with minor suggestions** — All critical items checked; non-blocking suggestions provided.
- **Changes required** — One or more blocking issues found; list them below.

### Blocking Issues (if any)

1.
2.
3.

### Suggestions (optional)

1.
2.
3.

---

*Maintained by the engineering team. Last updated: December 2026.*