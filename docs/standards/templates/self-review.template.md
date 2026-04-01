# Self-Review Checklist — WBS-TOOL

**Ticket ID:** [TICKET-XXX]  
**Feature:** [Feature name]  
**Author:** [Your name]  
**Date:** [YYYY-MM-DD]  
**Branch:** [feature/XXX]

---

## Pre-Review Self-Check

### Code Quality
- [ ] Code follows 10-style.md naming conventions (PascalCase, camelCase)
- [ ] Code follows 10-style.md formatting (4-space indent, 120 char line limit)
- [ ] No code duplication (DRY principle)
- [ ] Methods are focused (single responsibility)
- [ ] Unused imports and variables removed
- [ ] No console.log or debug statements left in code
- [ ] Comments explain "why", not "what"

### Architecture Compliance
- [ ] Follows Clean Architecture layers (API → App → Domain ← Infrastructure)
- [ ] Services are injected via constructor (not hardcoded)
- [ ] Repositories abstract data access (no DbContext leak)
- [ ] Domain entities contain business logic
- [ ] No cyclic dependencies between layers
- [ ] React components follow Redux + Router patterns
- [ ] No API calls directly in components (use Redux thunks)

### Testing
- [ ] Added unit tests for business logic (>= 80% coverage for critical)
- [ ] Added integration tests for APIs
- [ ] Added E2E tests for critical user flows
- [ ] All tests pass locally (`dotnet test` or `npm run test`)
- [ ] Test names follow Method_Scenario_Result convention
- [ ] Tests are isolated (no shared state between tests)
- [ ] No sleep/delays in tests

### Security
- [ ] No hardcoded secrets or API keys in code
- [ ] Input validation on server-side (never trust frontend-only)
- [ ] SQL queries use EF Core (never raw string concatenation)
- [ ] Authentication/authorization checks present where needed
- [ ] No logging of passwords, tokens, or sensitive data
- [ ] Error messages don't expose system internals

### Documentation
- [ ] Code has sufficient comments (explain "why")
- [ ] Public methods/classes have XML documentation
- [ ] Complex algorithms explained
- [ ] No broken links in documentation
- [ ] Spec-pack.md filled out with requirements and acceptance criteria

### Git & Commits
- [ ] Commits use conventional format (feat:, fix:, refactor:, etc.)
- [ ] Commit messages are clear and descriptive
- [ ] No merge conflicts in branch
- [ ] Branch is up-to-date with main
- [ ] No accidental commits of build artifacts, node_modules, .env files

### Performance
- [ ] No obvious performance regressions
- [ ] Database queries optimized (no N+1 queries)
- [ ] Frontend bundle size not significantly increased
- [ ] Async operations properly awaited (no blocking calls)

### Accessibility & UX
- [ ] UI changes tested in different browsers
- [ ] No console errors in browser dev tools
- [ ] Error messages are user-friendly
- [ ] Form validations work correctly (both frontend + backend)

---

## Issues Found

**Critical Issues (Block PR):**
- [ ] None / List critical issues here

**Major Issues (Should fix):**
- [ ] None / List major issues here

**Minor Issues (Nice to have):**
- [ ] None / List minor issues here

---

## Checklist Summary

| Category | Status | Notes |
|----------|--------|-------|
| Code Quality | ✅ / ⚠️ / ❌ | |
| Architecture | ✅ / ⚠️ / ❌ | |
| Testing | ✅ / ⚠️ / ❌ | |
| Security | ✅ / ⚠️ / ❌ | |
| Documentation | ✅ / ⚠️ / ❌ | |
| Git & Commits | ✅ / ⚠️ / ❌ | |
| Performance | ✅ / ⚠️ / ❌ | |
| UX & Accessibility | ✅ / ⚠️ / ❌ | |

---

## Ready for Review?

**Overall Assessment:** ✅ Ready / ⚠️ Has Issues / ❌ Not Ready

**Comments for Reviewer:**
[Add any context or notes for the code reviewer]

---

## Post-Merge Checklist

After merge to main:
- [ ] Monitor logs for errors
- [ ] Verify feature works in staging environment
- [ ] Check CI/CD pipeline passed
- [ ] Update any related documentation
- [ ] Notify relevant team members

---

**Last Updated:** [YYYY-MM-DD]  
**Template Source:** docs/standards/templates/self-review.template.md
