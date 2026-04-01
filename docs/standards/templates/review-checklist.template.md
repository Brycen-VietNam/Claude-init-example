# Code Review Checklist — <ticket-id>

**Pull Request:** [GitHub PR Link]  
**Ticket ID:** <ticket-id>  
**Author:** <name>  
**Reviewer:** <name>  
**Date:** YYYY-MM-DD  
**Status:** Approved / Needs Changes / Blocked

---

## Pre-Review

- [ ] PR description clearly explains what/why
- [ ] PR links to related ticket(s)
- [ ] No unrelated changes (stay focused)
- [ ] Branch name follows convention (feature/*, fix/*, refactor/*)
- [ ] CI/CD pipeline passes

---

## Code Quality

### Naming & Readability
- [ ] Classes/functions named clearly (PascalCase, camelCase)
- [ ] Variable names are descriptive (avoid single-letter except loops)
- [ ] No confusing abbreviations
- [ ] Comments explain "why", not "what"
- [ ] Code is self-documenting (logic is obvious)

**Review Notes:**
[Your observations]

---

### Architecture & Design
- [ ] Follows Clean Architecture pattern (correct layer)
- [ ] Single Responsibility Principle (one reason to change)
- [ ] Dependencies are injected (not hard-coded)
- [ ] No circular dependencies
- [ ] Appropriate design patterns used (Factory, Repository, etc.)
- [ ] Duplicated code refactored

**Review Notes:**
[Your observations]

---

### Error Handling & Validation
- [ ] Input validation on all user-provided data
- [ ] Appropriate exceptions thrown (not generic Exception)
- [ ] Error messages are helpful (not exposing internals)
- [ ] No bare `try-catch` blocks
- [ ] Database/API failures handled gracefully

**Backend Code Example Check:**
```csharp
// ✅ GOOD - Validates and throws specific exception
if (string.IsNullOrEmpty(name))
    throw new ArgumentException("Project name is required", nameof(name));

// ❌ BAD - Bare catch, generic exception
try { /* code */ } catch { }
```

**Frontend Code Example Check:**
```typescript
// ✅ GOOD - Specific error type
if (axios.isAxiosError(error)) {
  const status = error.response?.status;
  // Handle specific status
}

// ❌ BAD - Catches all, hides errors
try { /* code */ } catch { /* silent fail */ }
```

**Review Notes:**
[Your observations]

---

## Performance

### Database Queries (Backend)
- [ ] No N+1 queries (use eager loading)
- [ ] Appropriate indexes on filtered columns
- [ ] Query results limited (pagination if needed)
- [ ] No unnecessary `.ToList()` before filtering
- [ ] Async/await used for I/O operations

**Review Notes:**
[Your observations]

### Frontend Performance
- [ ] No unnecessary re-renders (use React.memo, useMemo)
- [ ] Code splitting implemented (lazy routes)
- [ ] Large lists use virtual scrolling or pagination
- [ ] API calls debounced (search, auto-complete)
- [ ] No memory leaks in useEffect cleanup

**Review Notes:**
[Your observations]

---

## Security

- [ ] No hardcoded secrets (API keys, passwords, tokens)
- [ ] Input sanitized against XSS (frontend)
- [ ] Parameterized queries used (backend)
- [ ] Authentication/authorization checks in place
- [ ] No sensitive data in logs
- [ ] HTTPS/TLS enforced (if applicable)
- [ ] CORS policy appropriate
- [ ] No weak crypto (MD5, SHA1) — use BCrypt, Argon2

**Review Notes:**
[Your observations]

---

## Testing

- [ ] Unit tests added for new logic
- [ ] Integration tests for APIs/controllers
- [ ] E2E tests for critical flows
- [ ] Test coverage >= 80% for new code
- [ ] Edge cases and error paths tested
- [ ] Tests are not flaky (don't use sleeps)
- [ ] Mock data realistic

**Backend Example:**
```csharp
// ✅ GOOD - Covers happy path, error case, edge case
[Fact] public void ValidInput_ReturnsResource() { }
[Fact] public void InvalidInput_ThrowsException() { }
[Fact] public void EmptyName_ThrowsException() { }
```

**Frontend Example:**
```typescript
// ✅ GOOD - Component renders, user interactions, error states
it('renders with correct props', () => { });
it('calls onSelect when item clicked', () => { });
it('shows error when API fails', () => { });
```

**Review Notes:**
[Your observations]

---

## Documentation

- [ ] Code follows inline comment guidelines (why, not what)
- [ ] API endpoints documented (Swagger/JSDoc)
- [ ] Complex logic explained
- [ ] README updated if needed
- [ ] Architecture doc updated if architectural change
- [ ] Migration scripts documented (database)

**Review Notes:**
[Your observations]

---

## Standards Compliance

### Coding Standards
- [ ] Follows docs/standards/coding.md
- [ ] Proper indentation (4 spaces)
- [ ] Line length reasonable (< 120 chars preferred)
- [ ] Consistent with codebase style
- [ ] No linting errors (eslint, StyleCop)
- [ ] Formatted properly (prettier, roslyn)

### Testing Standards
- [ ] Follows docs/standards/testing.md
- [ ] Test naming convention: `Method_Scenario_Result`
- [ ] AAA pattern (Arrange, Act, Assert)
- [ ] No test interdependencies

### Security Standards
- [ ] Follows docs/standards/security.md
- [ ] Input validation implemented
- [ ] No authorization bypass
- [ ] Audit logging for sensitive ops

**Review Notes:**
[Your observations]

---

## Functionality & Behavior

### Feature Works as Specified
- [ ] Matches spec-pack requirements
- [ ] All acceptance criteria met
- [ ] UI matches design/mockup
- [ ] No regressions in existing features
- [ ] Handles edge cases gracefully

**Testing Notes:**
[Manual testing notes, browser/device tested]

### Integration Points
- [ ] API contract matches spec
- [ ] Frontend correctly calls API
- [ ] Database schema aligns with code
- [ ] Backward compatible (if public API)

**Review Notes:**
[Your observations]

---

## Potential Issues & Questions

### Blocker Issues
- [ ] Issue 1: [Description] → Must fix before merge

### Suggestions (Non-blocking)
- [ ] Suggestion 1: Could refactor X to improve readability
- [ ] Suggestion 2: Consider using pattern Y for similar cases

### Questions for Author
1. **Q:** [Your question]  
   **A:** [Author response]

2. **Q:** [Your question]  
   **A:** [Author response]

---

## File-by-File Comments

### File: `WBS_BE/src/WBS.API/Controllers/ResourceController.cs`

**Line 25-30:** Nice validation logic, but consider extracting to validator class  
**Line 45:** Why using specific `ResourceNotFoundException` instead of generic? ✅ Good practice  
**Line 60:** Recommend adding `[Authorize]` attribute for security

---

### File: `WBS_FE/src/components/ResourceForm.tsx`

**Line 12:** Consider memoizing with `React.memo()` to prevent unnecessary re-renders  
**Line 35:** Error message hardcoded — use i18n from context  
**Line 50:** Nice use of custom hook for form state management

---

### File: `WBS_BE/tests/WBS.IntegrationTests/ResourceControllerTests.cs`

**Line 40:** Good test coverage for error cases  
**Line 85:** Recommend also testing concurrent updates  

---

## Final Assessment

### Summary
[1-2 sentence overall assessment]

### Verdict
- [ ] ✅ **APPROVED** — Ready to merge
- [ ] 🔶 **APPROVED WITH MINOR COMMENTS** — Fix nitpicks, then merge
- [ ] 🔴 **NEEDS CHANGES** — Address issues before re-review
- [ ] 🚫 **BLOCKED** — Critical issues, needs major rework

### Action Items for Author
- [ ] Address blocker issues
- [ ] Consider suggestions (optional)
- [ ] Update PR description if scope changed
- [ ] Rebase on main if conflicts exist
- [ ] Request re-review after changes

---

## Sign-Off

**Reviewer:** [name]  
**Date:** YYYY-MM-DD  
**GitHub Handle:** [@username](https://github.com/username)

**Approval:** [Reviewer Signature / Checkbox]

---

## Post-Merge Checklist

- [ ] PR merged to main branch
- [ ] CI/CD pipeline completes successfully
- [ ] Deployment to staging triggered (if applicable)
- [ ] Feature tested on staging
- [ ] Documentation updated in wiki/docs
- [ ] Team notified of changes (Slack)
- [ ] Ticket moved to Done

---

**Related Documents:**
- [Spec Pack](./spec-pack.template.md)
- [Implementation Plan](./impl-plan.template.md)
- [Test Plan](./test-plan.template.md)
- [Coding Standards](../coding.md)
- [Testing Standards](../testing.md)
