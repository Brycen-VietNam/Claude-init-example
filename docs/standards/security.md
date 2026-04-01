# Security Standards

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Focus:** Authentication, authorization, data protection, secure coding

---

## 1. Authentication (Backend)

### JWT Token Implementation

**Token Configuration**
```csharp
// In appsettings.json (development)
{
  "Jwt": {
    "Secret": "your-secret-key-min-32-chars...",
    "Issuer": "wbs-tool",
    "Audience": "wbs-frontend",
    "ExpirationMinutes": 60
  }
}

// Production: Use Azure Key Vault or similar
```

**Token Generation**
```csharp
public class AuthService
{
    public string GenerateJwtToken(User user)
    {
        var claims = new List<Claim>
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim("role", user.Role.ToString()),
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtSecret));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _jwtIssuer,
            audience: _jwtAudience,
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(_jwtExpirationMinutes),
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

**Token Validation**
```csharp
// Startup configuration
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = _jwtIssuer,
            ValidateAudience = true,
            ValidAudience = _jwtAudience,
            ValidateLifetime = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtSecret)),
        };
    });
```

### Password Management

**Password Hashing** (Use BCrypt, NOT MD5/SHA1)
```csharp
// Hash password on registration
var hashedPassword = BCrypt.Net.BCrypt.HashPassword(password, workFactor: 12);

// Verify on login
bool isValid = BCrypt.Net.BCrypt.Verify(password, hashedPassword);
```

**Password Requirements**
- Minimum 8 characters
- Must include: uppercase, lowercase, digit, special character
- Prohibit common patterns (123456, password, qwerty)
- No user information (email, username)

**Validation Code**
```csharp
public static class PasswordValidator
{
    public static bool IsValid(string password)
    {
        if (password.Length < 8) return false;
        if (!password.Any(char.IsUpper)) return false;
        if (!password.Any(char.IsLower)) return false;
        if (!password.Any(char.IsDigit)) return false;
        if (!password.Any(c => !char.IsLetterOrDigit(c))) return false;
        return true;
    }
}
```

### Session Management

**Token Expiration & Refresh**
- Access token: 1 hour expiration
- Refresh token: 7 days expiration (stored in secure HttpOnly cookie)
- Auto-refresh: Client attempts refresh if access token expires
- Logout: Invalidate refresh token server-side

**Secure Token Storage** (Frontend)
```typescript
// ✅ SECURE - HttpOnly cookie (httpOnly flag prevents JS access)
// Backend sets: Set-Cookie: refreshToken=...; HttpOnly; Secure; SameSite=Strict

// ⚠️ LESS SECURE - localStorage (susceptible to XSS)
localStorage.setItem('accessToken', token);

// ❌ INSECURE - sessionStorage persists with page reload
sessionStorage.setItem('accessToken', token);
```

---

## 2. Authorization (Backend)

### Role-Based Access Control (RBAC)

**Roles Definition**
```csharp
public enum UserRole
{
    Admin,       // Full system access
    Manager,     // Manage projects, users, tasks
    TeamMember,  // Create, edit own tasks; read project tasks
    Viewer,      // Read-only access
}
```

**Authorization Attributes**
```csharp
[HttpPost]
[Authorize(Roles = "Admin, Manager")]
public async Task<IActionResult> CreateProject([FromBody] CreateProjectCommand cmd)
{
    // Only Admin or Manager can create projects
}

[HttpPatch("{id}")]
[Authorize]
public async Task<IActionResult> UpdateTask(Guid id, [FromBody] UpdateTaskCommand cmd)
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    var task = await _repository.GetAsync(id);
    
    // Check ownership or manager role
    if (task.AssignedToId != userId && !User.IsInRole("Manager"))
    {
        return Forbid();
    }

    // Proceed with update
}
```

**Policy-Based Authorization** (For Complex Rules)
```csharp
// Startup
services.AddAuthorizationPolicies();

// Policy definition
public class AuthorizationExtensions
{
    public static void AddAuthorizationPolicies(this IServiceCollection services)
    {
        services.AddAuthorization(options =>
        {
            options.AddPolicy("CanEditProject", policy =>
                policy.RequireAssertion(context =>
                {
                    var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
                    var projectId = // Extract from route
                    // Check if user owns project OR is project manager
                    return IsProjectOwner(userId, projectId) || IsProjectManager(userId, projectId);
                }));
        });
    }
}

// Usage
[Authorize(Policy = "CanEditProject")]
public async Task<IActionResult> UpdateProject(Guid id, UpdateProjectCommand cmd)
{
    // Protected by policy
}
```

---

## 3. Input Validation & Sanitization

### Backend Validation

**Fluent Validation**
```csharp
public class CreateProjectValidator : AbstractValidator<CreateProjectCommand>
{
    public CreateProjectValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Project name is required")
            .Length(1, 255).WithMessage("Project name must be between 1 and 255 characters")
            .Matches(@"^[a-zA-Z0-9\s\-_.()&/]+$").WithMessage("Project name contains invalid characters");

        RuleFor(x => x.Description)
            .MaximumLength(1000).WithMessage("Description must not exceed 1000 characters");
    }
}
```

**Validation Middleware**
```csharp
// Startup
services.AddFluentValidation(config =>
    config.RegisterValidatorsFromAssembly(typeof(Program).Assembly));

// Auto-validation on controller action
[HttpPost]
public async Task<IActionResult> CreateProject([FromBody] CreateProjectCommand cmd)
{
    // Validation happens automatically; if invalid, returns 400 Bad Request
    // with detailed validation errors
}
```

### Frontend Validation

**Client-Side Input Validation** (React)
```typescript
const validateProjectName = (name: string): string | undefined => {
  if (!name) return 'Project name is required';
  if (name.length > 255) return 'Name must be ≤ 255 characters';
  if (!/^[a-zA-Z0-9\s\-_.()&/]+$/.test(name)) return 'Invalid characters';
  return undefined;
};

// In form
const [name, setName] = useState('');
const [error, setError] = useState<string>();

const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  const value = e.target.value;
  setName(value);
  setError(validateProjectName(value));
};
```

**⚠️ IMPORTANT:** Frontend validation is for UX only. Always validate on backend!

---

## 4. Data Protection

### Encryption

**In Transit (HTTPS/TLS)**
```csharp
// Enforce HTTPS
app.UseHsts(); // HTTP Strict Transport Security
app.UseHttpsRedirection();

// Secure cookie settings
services.Configure<CookiePolicyOptions>(options =>
{
    options.MinimumSameSitePolicy = SameSiteMode.Strict;
    options.Secure = CookieSecurePolicy.Always;
    options.HttpOnly = true;
});
```

**At Rest** (Database)
- Sensitive fields (passwords) are hashed with BCrypt, not encrypted
- Secrets (API keys) stored in Key Vault, not code
- PII (personal info) should be encrypted if compliance required

```csharp
// ✅ Correct - Hash passwords
var passwordHash = BCrypt.HashPassword(password);
user.PasswordHash = passwordHash;

// ❌ Incorrect - Encrypt passwords (reversible, not safe)
user.Password = AesEncrypt(password);
```

### Audit Logging

**What to Log**
- User login/logout attempts (successful & failed)
- Data modifications (Create, Update, Delete with old/new values)
- Access to sensitive operations
- Authorization failures
- Error stack traces (only in logs, not to client)

**Audit Log Service** (Backend)
```csharp
public class AuditLogService
{
    public async Task LogAsync(string userId, string action, string entityType, 
        Guid entityId, object? oldValues = null, object? newValues = null)
    {
        var log = new AuditLog
        {
            UserId = userId,
            Action = action,
            EntityType = entityType,
            EntityId = entityId,
            OldValues = JsonSerializer.Serialize(oldValues),
            NewValues = JsonSerializer.Serialize(newValues),
            Timestamp = DateTime.UtcNow,
        };

        _context.AuditLogs.Add(log);
        await _context.SaveChangesAsync();
    }
}

// Usage
await _auditLog.LogAsync(userId, "Update", "Task", taskId, oldTask, newTask);
```

**Log Format** (Structured, Serilog)
```json
{
  "Timestamp": "2026-04-01T14:30:25Z",
  "Level": "Information",
  "MessageTemplate": "Task updated",
  "UserId": "user-123",
  "Action": "Update",
  "EntityType": "Task",
  "EntityId": "task-456",
  "OldValues": {"Status": "todo"},
  "NewValues": {"Status": "in_progress"},
  "TraceId": "0HN1GC7JG4M6V:00000001"
}
```

---

## 5. API Security

### CORS Configuration

**Secure CORS Policy** (Backend)
```csharp
var allowedOrigins = new[] { "https://app.wbs-tool.com" };

services.AddCors(options =>
{
    options.AddPolicy("SecurePolicy", policy =>
    {
        policy
            .WithOrigins(allowedOrigins)
            .AllowAnyMethod()
            .AllowAnyHeader()
            .AllowCredentials()
            .WithExposedHeaders("Content-Disposition"); // For file downloads
    });
});

app.UseCors("SecurePolicy");
```

**CSRF Protection** (If using cookies)
```csharp
services.AddAntiforgery(options =>
{
    options.Cookie.HttpOnly = true;
    options.Cookie.Secure = true;
    options.Cookie.SameSite = SameSiteMode.Strict;
});
```

### Rate Limiting

**Prevent Brute Force & DoS**
```csharp
// Add rate limiting
services.AddRateLimiter(options =>
{
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value ?? context.Connection.RemoteIpAddress?.ToString() ?? "anonymous",
            factory: partition => new FixedWindowRateLimiterOptions
            {
                AutoReplenishment = true,
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1),
            }));
});

app.UseRateLimiter();
```

### API Key Rotation

**Secrets Management** (Environment Variables / Key Vault)
```csharp
// ✅ Correct - Load from env/vault
var jwtSecret = configuration["Jwt:Secret"]; // From environment variable

// ❌ NEVER hardcode secrets
const string JwtSecret = "hardcoded-secret"; // VULNERABLE!
```

---

## 6. Database Security

### SQL Injection Prevention

**EF Core Parameterized Queries** (Automatic)
```csharp
// ✅ SAFE - EF Core parameterizes automatically
var projects = await _context.Projects
    .Where(p => p.Name == userInput) // Parameterized internally
    .ToListAsync();

// ❌ VULNERABLE - String concatenation (NEVER DO THIS!)
var projects = await _context.Projects
    .FromSqlInterpolated($"SELECT * FROM Projects WHERE Name = {userInput}") // UNSAFE
    .ToListAsync();
```

**Prepared Statements** (If using raw SQL)
```csharp
var projectId = Guid.Parse(userInput);

// ✅ SAFE - Parameterized
var projects = await _context.Projects
    .FromSqlInterpolated($"SELECT * FROM Projects WHERE Id = {projectId}")
    .ToListAsync();
```

### Least Privilege Database Access

**Database User Roles**
```sql
-- Application user (limited permissions)
CREATE USER app_user WITH PASSWORD 'securepassword';
GRANT SELECT, INSERT, UPDATE, DELETE ON Projects TO app_user;

-- Read-only user (reporting)
CREATE USER reports_user WITH PASSWORD 'securepassword';
GRANT SELECT ON Projects TO reports_user;

-- Admin user (migrations, DDL)
CREATE ADMIN admin_user WITH PASSWORD 'securepassword';
```

---

## 7. Frontend Security

### XSS Prevention

**Content Escaping** (React Auto-escapes JSX)
```typescript
// ✅ SAFE - React escapes content by default
const comment = userInput; // Could be "<script>alert('xss')</script>"
return <div>{comment}</div>; // Safely escaped in DOM

// ❌ UNSAFE - Dangerously set inner HTML
return <div dangerouslySetInnerHTML={{ __html: userInput }} />;
```

**Sanitize HTML** (If necessary)
```typescript
import DOMPurify from 'dompurify';

const sanitized = DOMPurify.sanitize(userInput);
return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
```

### CSRF Protection

**Token-Based CSRF** (Automatic with Secure Cookies)
```typescript
// Backend sets CSRF token in response header
// Frontend includes in request header (if using traditional forms)
fetch('/api/projects', {
  method: 'POST',
  headers: {
    'X-CSRF-Token': csrfToken, // From cookie
  },
  body: JSON.stringify(data),
});
```

### Dependency Security

**Check Dependencies for Vulnerabilities**
```bash
# npm audit
npm audit

# npm audit fix
npm audit fix

# Backend - NuGet
dotnet list package --vulnerable
```

---

## 8. Environment-Specific Security

### Development
- ✅ Can use weaker passwords, shorter token expiration for testing
- ✅ Can expose detailed error messages for debugging
- ✅ HTTP allowed (no HTTPS requirement)

### Staging
- ✅ Should mirror production closely
- ✅ Use production-like secrets (but test credentials)
- ✅ HTTPS enabled
- ✅ Audit logging enabled

### Production
- ❌ NO default credentials
- ❌ NO detailed error messages to clients
- ❌ HTTPS mandatory
- ❌ Rate limiting enabled
- ❌ WAF (Web Application Firewall) recommended
- ❌ Regular security audits
- ❌ Secrets in Key Vault
- ❌ CORS policy strict

---

## 9. Security Checklist

### Before Deployment
- [ ] All secrets removed from code (no .env.example with real values)
- [ ] HTTPS/TLS configured
- [ ] CORS policy scoped to allowed origins
- [ ] Rate limiting enabled
- [ ] Input validation enabled (frontend + backend)
- [ ] Authentication mechanism verified (JWT, OAuth)
- [ ] Authorization checks in place (RBAC/policies)
- [ ] Audit logging enabled
- [ ] Error messages don't expose system details
- [ ] Dependencies checked for vulnerabilities
- [ ] Passwords hashed with BCrypt/Argon2
- [ ] Database backups configured
- [ ] Logs rotated and secured

### Code Review Security Questions
- [ ] Does the code validate all user inputs?
- [ ] Does it properly escape output (XSS prevention)?
- [ ] Are there any SQL injection risks?
- [ ] Are secrets hardcoded anywhere?
- [ ] Is sensitive data logged?
- [ ] Does authentication/authorization work correctly?
- [ ] Are error messages safe?

---

## 10. Incident Response

### If a Security Issue is Discovered

1. **Contain:** Stop affected system
2. **Assess:** Determine scope (what data, how many users)
3. **Notify:** Inform security team, potentially users/regulators
4. **Remediate:** Fix the vulnerability
5. **Review:** Post-incident analysis (RCA)
6. **Document:** Update security procedures

### Common Vulnerabilities (OWASP Top 10)

| Risk | Mitigation |
|------|-----------|
| Injection | Parameterized queries, input validation |
| Broken auth | JWT validation, strong passwords, MFA |
| Sensitive data | Encryption at rest/transit, HTTPS, hashing |
| XXE | Disable external entities in XML parsers |
| Broken access | RBAC, authorization checks, audit logging |
| Misconfiguration | Security headers, CORS policy, error handling |
| XSS | Content escaping, DOMPurify, CSP headers |
| Deserialization | Validate serialized objects, type checking |
| Logging | Audit trails, secure log storage, retention policy |
| Using components with known vulns | Dependency scanning, regular updates |

---

**Last Updated:** 2026-04-01  
**Evidence Source:** Phase 0-B Step 3 (`/setup.standards`)

<!-- Standards: Security.md | Related: rules/30-security.md -->
