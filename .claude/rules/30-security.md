# Security Rules — WBS-TOOL

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Based on:** docs/standards/security.md

---

## Core Security Rules

### 1. Authentication & Authorization

**MUST:**
- ✅ Use JWT tokens for API authentication
- ✅ Validate JWT on every protected endpoint
- ✅ Hash passwords with BCrypt (workFactor >= 12)
- ✅ Implement role-based access control (RBAC)
- ✅ Check authorization before sensitive operations

**NEVER:**
- ❌ Hardcode JWT secret (use appsettings, Key Vault)
- ❌ Store plaintext passwords
- ❌ Use weak password hash (MD5, SHA1)
- ❌ Skip authorization checks (trust user input)

**Example:**
```csharp
// ✅ CORRECT
[HttpPost]
[Authorize(Roles = "Admin, Manager")]
public async Task<IActionResult> CreateProject(CreateProjectCommand cmd)
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    // Check user can create projects...
}

// ❌ WRONG
[HttpPost]
public async Task<IActionResult> CreateProject(CreateProjectCommand cmd)
{
    // Anyone can call this!
}
```

---

### 2. Input Validation

**MUST:**
- ✅ Validate ALL user inputs (frontend AND backend)
- ✅ Use Fluent Validation (backend)
- ✅ Reject invalid data with 400 Bad Request
- ✅ Validate file uploads (size, type)

**NEVER:**
- ❌ Trust frontend validation alone
- ❌ Skip validation for "trusted" users
- ❌ Accept user input without checking

**Example:**
```csharp
// ✅ CORRECT - Server-side validation
public class CreateProjectValidator : AbstractValidator<CreateProjectCommand>
{
    public CreateProjectValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name required")
            .Length(1, 255).WithMessage("Name max 255 chars")
            .Matches(@"^[a-zA-Z0-9\s\-_.()&/]+$").WithMessage("Invalid characters");
    }
}

// Frontend validation too (for UX), but not security
```

---

### 3. Data Protection

#### Encryption at Transit
**MUST:**
- ✅ Use HTTPS/TLS for all communication
- ✅ Set `Secure` flag on cookies
- ✅ Use `HttpOnly` flag on sensitive cookies

#### Encryption at Rest
**MUST:**
- ✅ Hash passwords with BCrypt
- ✅ Store secrets in Key Vault (not code)
- ✅ Encrypt PII if compliance required

**NEVER:**
- ❌ Use weak crypto (MD5, SHA1, DES)
- ❌ Hardcode secrets in code
- ❌ Encrypt passwords (hash them instead)

**Example:**
```csharp
// ✅ CORRECT - Hash passwords
var hashedPassword = BCrypt.Net.BCrypt.HashPassword(password, workFactor: 12);
user.PasswordHash = hashedPassword;

// ✅ CORRECT - Load secrets from config
var jwtSecret = configuration["Jwt:Secret"]; // From environment variable

// ❌ WRONG - Hardcoded secrets
const string ApiKey = "abc123..."; // EXPOSED!
```

---

### 4. SQL Injection Prevention

**MUST:**
- ✅ Use EF Core for queries (parameterized automatically)
- ✅ Use parameterized queries if raw SQL necessary
- ✅ Never concatenate user input into SQL

**Example:**
```csharp
// ✅ SAFE - EF Core parameterizes automatically
var projects = await _context.Projects
    .Where(p => p.Name == userInput)
    .ToListAsync();

// ✅ SAFE - Parameterized raw SQL
var projects = await _context.Projects
    .FromSqlInterpolated($"SELECT * FROM Projects WHERE Name = {userInput}")
    .ToListAsync();

// ❌ VULNERABLE - String concatenation
var projects = await _context.Projects
    .FromSql($"SELECT * FROM Projects WHERE Name = {userInput}") // UNSAFE!
    .ToListAsync();
```

---

### 5. Cross-Site Scripting (XSS) Prevention

**React automatically escapes JSX:**
```typescript
// ✅ SAFE - React escapes by default
const userInput = "<script>alert('xss')</script>";
return <div>{userInput}</div>; // Safely escaped
```

**NEVER:**
- ❌ Use `dangerouslySetInnerHTML` with user input
- ❌ Render HTML without sanitization

```typescript
// ❌ WRONG - Vulnerable to XSS
return <div dangerouslySetInnerHTML={{ __html: userInput }} />;

// ✅ CORRECT - Sanitize if necessary
const sanitized = DOMPurify.sanitize(userInput);
return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
```

---

### 6. Audit Logging

**MUST:**
- ✅ Log all sensitive operations (Create, Update, Delete)
- ✅ Log authentication attempts (success & failure)
- ✅ Log authorization failures
- ✅ Include user ID, timestamp, old/new values

**NEVER:**
- ❌ Log passwords, tokens, or secrets
- ❌ Log PII without good reason
- ❌ Disable audit logging in production

**Example:**
```csharp
// ✅ CORRECT - Audit sensitive operations
await _auditLog.LogAsync(
    userId: currentUserId,
    action: "Update",
    entityType: "Task",
    entityId: taskId,
    oldValues: oldTask,
    newValues: newTask);

// Log format (Serilog):
// [2026-04-01T14:30:25] [AUDIT] {"UserId":"user-123","Action":"Update",...}
```

---

## API Security Rules

### 1. CORS Configuration

**MUST:**
- ✅ Scope CORS to allowed origins only
- ✅ Use `AllowCredentials()` only if necessary
- ✅ Restrict methods and headers

```csharp
// ✅ CORRECT - Restrictive CORS
services.AddCors(options =>
{
    options.AddPolicy("SecurePolicy", policy =>
    {
        policy
            .WithOrigins("https://app.wbs-tool.com")
            .AllowAnyMethod()
            .AllowAnyHeader()
            .AllowCredentials();
    });
});

// ❌ WRONG - Open to all origins
policy.AllowAnyOrigin();
```

### 2. Rate Limiting

**MUST:**
- ✅ Implement rate limiting to prevent brute force
- ✅ Limit by user ID or IP address
- ✅ Return 429 Too Many Requests

### 3. Secrets Management

**MUST:**
- ✅ Store secrets in environment variables or Key Vault
- ✅ Never commit secrets to git (even encrypted)
- ✅ Rotate secrets regularly

**NEVER:**
- ❌ Commit `.env` file with real values
- ❌ Hardcode API keys in code
- ❌ Share secrets in chat or Slack

---

## Error Handling Security

**MUST:**
- ✅ Return generic error messages to clients
- ✅ Log detailed error information server-side
- ✅ Don't expose system internals in error messages

**Example:**
```csharp
// ✅ CORRECT - Generic error to client
catch (Exception ex)
{
    _logger.LogError(ex, "Database query failed for user {UserId}", userId);
    return StatusCode(500, "Something went wrong");
}

// ❌ WRONG - Exposes system details
return StatusCode(500, $"SQL error: {ex.Message}");
```

---

## Dependency Security

**MUST:**
- ✅ Scan dependencies for vulnerabilities regularly
- ✅ Keep dependencies updated
- ✅ Review security advisories

**Commands:**
```bash
# Backend - Check NuGet packages
dotnet list package --vulnerable

# Frontend - Check npm packages
npm audit
npm audit fix
```

---

## Environment-Specific Security

### Development
- ✅ Can use weaker passwords for testing
- ✅ Can expose detailed error messages for debugging
- ✅ HTTP allowed (no HTTPS requirement)

### Staging
- ✅ Should mirror production
- ✅ HTTPS enabled
- ✅ Use test credentials (not production)

### Production
- ❌ NO default credentials
- ❌ NO detailed error messages to clients
- ❌ HTTPS mandatory
- ❌ Rate limiting enabled
- ❌ Audit logging enabled
- ❌ Secrets in Key Vault
- ❌ Regular security audits

---

## Security Checklist

### Before Deployment
- [ ] All secrets removed from code (no hardcoded API keys)
- [ ] HTTPS/TLS configured
- [ ] CORS policy scoped to allowed origins
- [ ] Rate limiting enabled
- [ ] Input validation enabled (frontend + backend)
- [ ] Authentication configured (JWT, password hashing)
- [ ] Authorization checks in place (roles, policies)
- [ ] Audit logging enabled
- [ ] Error messages don't expose internals
- [ ] Dependencies checked for vulnerabilities
- [ ] Database backups configured
- [ ] Logs rotated and secured

### Code Review
- [ ] Does the code validate all inputs?
- [ ] Does it escape output (XSS prevention)?
- [ ] Are there SQL injection risks?
- [ ] Are secrets hardcoded?
- [ ] Is sensitive data logged?
- [ ] Does auth/authz work correctly?
- [ ] Are error messages safe?

---

## Incident Response

**If security issue discovered:**
1. **Contain:** Disable affected system
2. **Assess:** What data was exposed? How many users?
3. **Notify:** Inform security team, potentially users
4. **Remediate:** Fix vulnerability
5. **Review:** Post-incident analysis
6. **Document:** Update security procedures

---

## OWASP Top 10 Mitigation

| Risk | Mitigation |
|------|-----------|
| Injection | Parameterized queries (EF Core), input validation |
| Broken Auth | JWT validation, strong passwords, RBAC |
| Sensitive Data | HTTPS/TLS, hashing, encryption, audit logging |
| XXE | Disable external entities in XML parsers |
| Broken Access | RBAC, authorization checks, audit logging |
| Misconfiguration | Security headers, CORS policy, error handling |
| XSS | Content escaping, DOMPurify, CSP headers |
| Deserialization | Validate objects, type checking |
| Logging | Audit trails, secure storage, retention policy |
| Components | Dependency scanning, regular updates |

---

**Last Updated:** 2026-04-01  
**Evidence Source:** docs/standards/security.md

<!-- Rules: 30-security.md | Standards: docs/standards/security.md -->
