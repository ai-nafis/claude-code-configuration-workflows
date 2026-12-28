# Naming Conventions

This file contains detailed naming conventions for the project. It is referenced from the project-level `.claude/CLAUDE.md` via `@./standards/naming.md`.

All identifiers must follow these rules consistently across the entire codebase.

---

## 1. Files and Directories

| Item | Convention | Example |
|------|-----------|---------|
| Source files | `kebab-case` | `user-auth.ts`, `config-loader.py` |
| Test files | `<name>.test.<ext>` or `<name>.spec.<ext>` | `user-auth.test.ts` |
| Configuration files | `kebab-case` or all lowercase | `claude-settings.json`, `.eslintrc` |
| Directories | `kebab-case` | `src/components/`, `utils/helpers/` |
| Markdown docs | `kebab-case` | `api-reference.md`, `contributing.md` |
| Environment files | `.env` pattern | `.env.example`, `.env.local` |

---

## 2. Identifiers

| Identifier Type | Convention | Example |
|----------------|-----------|---------|
| Variables / constants | `camelCase` | `userCount`, `maxRetries`, `apiBaseUrl` |
| Constants (module-level, immutable) | `UPPER_SNAKE_CASE` | `MAX_RETRY_ATTEMPTS`, `DEFAULT_TIMEOUT_MS` |
| Functions / methods | `camelCase` | `calculateTotal()`, `fetchUserData()` |
| Classes / interfaces / types | `PascalCase` | `UserService`, `ApiResponse`, `ConfigOptions` |
| React components | `PascalCase` | `UserProfile`, `NavigationBar` |
| Enum members | `PascalCase` (preferred) or `UPPER_SNAKE_CASE` | `Status.Active`, `HTTP_STATUS.OK` |
| Acronyms in names | Treat as a word, capitalize first letter only | `parseXml`, `loadHtml`, `ApiClient` |

### 2.1 Boolean and Predicate Naming

Boolean variables and functions should read as assertions:

- ✅ `isActive`, `hasPermission`, `canDelete`, `shouldRetry`, `wasSuccessful`
- ❌ Avoid negated names like `isNotActive`, `noErrors` — use `isInactive`, `hasErrors`

### 2.2 Abbreviations and Acronyms

- Avoid abbreviations unless they are universally understood in the domain.
- Keep acronyms to 3–5 characters maximum; spell out longer ones.
- Example: `url` over `uri` when referring to web addresses; `id` is acceptable.

### 2.3 Temporary / Loop Variables

- Single-letter names are acceptable only in very short scopes (e.g., loop counters `i`, `j`, `k`).
- Prefer descriptive names even in short loops: `index`, `item`, `entry`, `key`, `value`.

---

*Maintained by the engineering team. Last updated: December 2026.*