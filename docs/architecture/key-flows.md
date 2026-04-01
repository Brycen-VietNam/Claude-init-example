# WBS-TOOL Key Flows

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Format:** PlantUML sequence diagrams showing critical user journeys

---

## Flow 1: User Login & Authentication

### Participants
- **Browser** — User's web client
- **WBS_FE/src/router.tsx** — React Router + Auth check
- **WBS_FE/src/services/global/** — Global state (auth)
- **WBS_BE/src/WBS.API/Controllers/AuthController** — Auth endpoint
- **WBS_BE/src/WBS.Application/Features/Auth/** — Auth service
- **WBS_BE/src/WBS.Infrastructure/Persistence/** — User repository

### Sequence Diagram

```
Browser          Router               GlobalState        AuthController        AuthService        UserRepository
  |                 |                      |                  |                   |                  |
  |--login form---->|                      |                  |                   |                  |
  |                 |--dispatch action---->|                  |                   |                  |
  |                 |                      |--POST /auth----->|                   |                  |
  |                 |                      |                  |--validate input-->|                   |
  |                 |                      |                  |<--OK---|          |                   |
  |                 |                      |                  |--authenticate---->|                   |
  |                 |                      |                  |                   |--query user----->|
  |                 |                      |                  |                   |<--user record----|
  |                 |                      |                  |                   |--verify password-|
  |                 |                      |                  |<--token (JWT)-----|                   |
  |                 |                      |<--JSON response---|                   |                   |
  |                 |<--store token--------| (token + user)    |                   |                   |
  |<--redirect to /en/dashboard|            |                  |                   |                   |
  |                 |                      |                  |                   |                   |
  |                 |--check middleware--->| (token valid?)    |                   |                   |
  |                 |<--permit access------|                   |                   |                   |
  |                 |                      |                   |                   |                   |

alt error: Invalid credentials
  |                 |                  |
  |                 |<--401 Unauthorized|
  |                 |--show error------>|
  |                 |  "Invalid email or password"
  |                 |                  |
end
```

### Error Cases
- **Invalid email/password:** → 401 Unauthorized response
- **Account locked:** → 403 Forbidden (too many attempts)
- **Server error:** → 500 + error logging
- **Token expired on load:** → Auto-redirect to login

### Evidence
- Token stored in `localStorage` (key: `KEY_TOKEN`)
- Router checks token before allowing admin routes
- Token attached to subsequent API requests via Authorization header
- Source: [WBS_FE/src/router.tsx:27-28](WBS_FE/src/router.tsx#L27-L28)

---

## Flow 2: Create Work Breakdown Structure (WBS) Node

### Participants
- **Browser** — User interaction in WBS tree UI
- **WBS_FE/src/pages/project/** — Project detail page
- **WBS_FE/src/components/** — WBS tree component
- **WBS_FE/src/services/crud/** — CRUD Redux state
- **WBS_BE/src/WBS.API/Controllers/WorkBreakdownController** — WBS endpoint
- **WBS_BE/src/WBS.Application/Features/WorkBreakdown/** — WBS service
- **WBS_BE/src/WBS.Domain/Entities/WorkBreakdownNode** — Domain model
- **WBS_BE/src/WBS.Infrastructure/Persistence/** — WBS repository

### Sequence Diagram

```
Browser          TreeComponent        CrudState           WBSController       WBSService         DomainEntity        Repository
  |                 |                      |                  |                   |                 |                  |
  |--new WBS node-->|                      |                  |                   |                 |                  |
  |                 |--fill form---------->|                  |                   |                 |                  |
  |(project, title, |                      |                  |                   |                 |                  |
  | parent_id)      |                      |                  |                   |                 |                  |
  |                 |--validate form----->|                   |                   |                 |                  |
  |                 |<--OK---|             |                  |                   |                 |                  |
  |                 |--dispatch------>     |--POST /wbs------>|                   |                 |                  |
  |                 |createWbsNode    |                   |--deserialize input|                 |                  |
  |                 |                 |                   |--validate & authorize|            |                  |
  |                 |                 |                   |--call service----->|                 |                  |
  |                 |                 |                   |                   |--create node-->|                  |
  |                 |                 |                   |                   |<--node (unsaved)-|                 |
  |                 |                 |                   |                   |--check domain rules|         |                  |
  |                 |                 |                   |                   |  (parent exists,  |         |                  |
  |                 |                 |                   |                   |   no cycles)      |         |                  |
  |                 |                 |                   |                   |--repository.add-->|             |
  |                 |                 |                   |                   |                   |--INSERT--->|
  |                 |                 |                   |                   |                   |<--id------|
  |                 |                 |                   |                   |--audit log------->|             |
  |                 |                 |<--JSON (node id)---|                   |                 |                  |
  |                 |<--update store--|                   |                   |                 |                  |
  |                 |  (new node)     |                   |                   |                 |                  |
  |<--show in tree--|                 |                   |                   |                 |                  |
  |                 |--notify success-|                   |                   |                 |                  |
  |                 |                 |                   |                   |                 |                  |

alt error: Validation failed
  |                 |                  |
  |<--400 Bad Request|
  | (invalid title, |
  |  parent not found)|
  |                 |
end

alt error: Authorization denied
  |                 |                  |
  |<--403 Forbidden |
  | (insufficient   |
  |  project access)|
  |                 |
end

alt error: Database constraint
  |                 |                  |
  |<--409 Conflict |
  | (concurrent     |
  |  parent delete) |
  |                 |
end
```

### Validation Rules
- **Input validation** (frontend): Title not empty, parent_id valid UUID
- **Business logic** (backend service): Parent node exists in project, no cycles
- **Domain rules** (entity): Title length limits, status transitions
- **Database constraints** (schema): Foreign key check, unique index if applicable

### Error Handling
- **400 Bad Request:** Invalid input (title, parent_id format)
- **401 Unauthorized:** Missing/expired JWT token
- **403 Forbidden:** User not project owner/admin
- **404 Not Found:** Parent node doesn't exist
- **409 Conflict:** Concurrent modification (parent deleted)
- **500 Server Error:** Unhandled exception → logged + error response

### Evidence
- Route: `POST /api/workbreakdown` (WBS_BE/src/WBS.API/)
- Command pattern: `CreateWorkBreakdownCommand` (WBS.Application/Features/)
- Domain validation: WorkBreakdownNode entity (WBS.Domain/Entities/)
- Source: [overview.md § 2 Backend Architecture](./overview.md#2-backend-architecture--clean-architecture-layers)

---

## Flow 3: Assign Task & Update Status

### Participants
- **Browser** — Task detail page
- **WBS_FE/src/pages/task/** — Task detail component
- **WBS_FE/src/services/crud/** — Task Redux state
- **WBS_BE/src/WBS.API/Controllers/TaskController** — Task endpoint
- **WBS_BE/src/WBS.Application/Features/Tasks/** — Task service
- **WBS_BE/src/WBS.Infrastructure/Persistence/** — Task repository
- **WBS_BE/src/WBS.Infrastructure/Services/AuditLogService** — Audit logging
- **File system** — Audit log output

### Sequence Diagram

```
Browser          TaskDetail           CrudState           TaskController       TaskService        Repository        AuditLogger
  |                 |                      |                  |                   |                  |                |
  |--assign task--->|                      |                  |                   |                  |                |
  |(to user_id, |                  |                  |                   |                  |                |
  | status=progress)|                  |                  |                   |                  |                |
  |                 |--validate------->|                   |                  |                   |                  |
  |                 |<--OK---|             |                  |                   |                  |                |
  |                 |--dispatch------>     |--PATCH /task---->|                   |                  |                |
  |                 |updateTask       |                   |--deserialize & validate|        |                |
  |                 |                 |                   |--check authorization---|        |                |
  |                 |                 |                   |--call service----->|                  |                |
  |                 |                 |                   |                   |--get task------->|                |
  |                 |                 |                   |                   |<--current state--|                |
  |                 |                 |                   |                   |--validate update |                |
  |                 |                 |                   |                   |  (status flow)   |                |
  |                 |                 |                   |                   |--notify assignee?|                |
  |                 |                 |                   |                   |--repository.update|                |
  |                 |                 |                   |                   |<--updated task---|                |
  |                 |                 |                   |                   |--enrich audit info|
  |                 |                 |                   |                   |--log operation--->|<--write audit--|
  |                 |                 |<--JSON (updated)----|                   |                  | log file       |
  |                 |<--update store--|                   |                   |                  |                |
  |                 |  (task state)   |                   |                   |                  |                |
  |<--show updated--|                 |                   |                   |                  |                |
  | task details    |                 |                   |                   |                  |                |
  |                 |--notify user--->|                   |                   |                  |                |
  |                 |"Task status changed"|              |                   |                  |                |

alt error: Invalid status transition
  |                 |                  |
  |<--422 Unprocessable Entity|
  | (cannot transition        |
  |  from done to progress)   |
  |                 |
end

alt error: User not assigned or project removed
  |                 |                  |
  |<--404 Not Found |
  |                 |
end
```

### State Machine (Task Status)
```
[todo] --user starts--> [in_progress]
[in_progress] --user submits--> [review]
[review] --manager approves--> [done]
[review] --manager rejects--> [in_progress]
[*] --cancel--> [cancelled]
```

### Audit Trail
- **Logged:** User ID, action (Update), old values, new values, timestamp
- **File:** `logs/audit-.log` (Serilog configuration)
- **Example:**
  ```
  [2026-04-01T14:30:25] [AUDIT] {"UserId": "user-123", "Action": "Update", "EntityType": "Task", 
    "EntityId": "task-456", "OldValues": {"Status": "todo"}, "NewValues": {"Status": "in_progress"}}
  ```

### Evidence
- Route: `PATCH /api/task/{id}` (WBS_BE/src/WBS.API/)
- Command: `UpdateTaskCommand` (WBS.Application/Features/)
- Audit: `AuditLogService` (WBS.Infrastructure/Services/)
- Source: [Program.cs § Serilog audit logging](../../../WBS_BE/src/WBS.API/Program.cs#L33-L45)

---

## Flow 4: View Project WBS Tree (Hierarchical Display)

### Participants
- **Browser** — Project detail page with WBS tree
- **WBS_FE/src/components/WBSTree** — Tree component (virtual scrolling)
- **WBS_FE/src/services/crud/** — WBS node state
- **WBS_FE/src/services/api/** — API client
- **WBS_BE/src/WBS.API/Controllers/WorkBreakdownController** — Get tree endpoint
- **WBS_BE/src/WBS.Application/Features/WorkBreakdown/** — Query service
- **WBS_BE/src/WBS.Infrastructure/Persistence/** — WBS repository (optimized query)

### Sequence Diagram

```
Browser          WBSTree              CrudState           API Client          QueryHandler       Repository        Database
  |                 |                      |                  |                   |                  |                |
  |--view project-->|                      |                  |                   |                  |                |
  |                 |--fetch tree-------->| (dispatch fetch)   |                  |                   |                |
  |                 |                 |--GET /workbreakdown? |                  |                   |                |
  |                 |                 |   project_id={id}   |                   |                  |                |
  |                 |                 |   include_tasks=1   |                   |                  |                |
  |                 |                 |   include_counts=1  |                   |                  |                |
  |                 |<-- + JWT token--|                     |                   |                  |                |
  |                 |                 |--deserialize------->|                   |                  |                |
  |                 |                 |                     |--authorize project-->|                |                |
  |                 |                 |                     |<--OK---|             |                |                |
  |                 |                 |                     |--execute query----->|                |                |
  |                 |                 |                     |                     |--SELECT nodes---->|              |
  |                 |                 |                     |                     |--with counts---->|              |
  |                 |                 |                     |                     |--eager load------>|              |
  |                 |                 |                     |                     |   (tasks, subtasks)|            |
  |                 |                 |                     |                     |<--tree structure--|              |
  |                 |                 |<--flatten to DTO----|                     |                  |                |
  |                 |                 |<--JSON array--------|                     |                  |                |
  |                 |<--update store--|                     |                     |                  |                |
  |                 |  (tree nodes)   |                     |                     |                  |                |
  |--render tree--->|                 |                     |                     |                  |                |
  |  (virtualscroll)|                 |                     |                     |                  |                |
  |--expand node--->|                 |                     |                     |                  |                |
  |                 |--toggle expand->|                     |                     |                  |                |
  |                 |<--local state---|                     |                     |                  |                |
  |(show children)  |                 |                     |                     |                  |                |

alt lazy-load on expand (for very large projects)
  |                 |--fetch children-->|                     |                  |                   |                |
  |                 |                   |--GET /workbreakdown/|                  |                   |                |
  |                 |                   |   parent_id={id}    |                  |                   |                |
  |                 |                   |<--children JSON-----|                  |                   |                |
  |                 |<--insert children-|                     |                  |                   |                |
  |                 |  into tree state  |                     |                  |                   |                |
end
```

### Query Optimization
- **Indexes:** `idx_project_parent` on (project_id, parent_id)
- **Eager loading:** Include tasks, task counts, subtask counts
- **DTO mapping:** Flatten tree structure for JSON response
- **Pagination:** Optional pagination for root-level nodes if >1000

### Frontend Display
- **Virtual scrolling:** Render only visible nodes (performance)
- **Expand/collapse:** Local state, server-side query for children if needed
- **Nested indentation:** CSS based on node depth (level)
- **Task counts:** Badge showing # tasks per node

### Evidence
- Route: `GET /api/workbreakdown?project_id={id}` (WBS_BE/src/WBS.API/)
- Query: `GetWorkBreakdownTreeQuery` (WBS.Application/Features/)
- Repository query: Join with tasks table for counts
- Source: [overview.md § 4 Database Design](./overview.md#4-database-design)

---

## Flow 5: Error Handling & Recovery

### Global Exception Handler Middleware

**Participants**
- **Frontend:** Request fails
- **Backend API Middleware:** Exception caught
- **Exception Handler:** Log & format response
- **Serilog:** Write to logs
- **Frontend:** Display user-friendly error

### Sequence Diagram

```
API Request        Middleware           ExceptionHandler    Serilog           Browser
  |                   |                      |               |                  |
  |--processing------>|                      |               |                  |
  |                   |--[exception]-------->|               |                  |
  |                   |                      |--log error--->| (logs/app-.log)  |
  |                   |                      |               |                  |
  |                   |<--error response-----|               |                  |
  |<--HTTP response---|                      |               |                  |
  |  (with error code)|                      |               |                  |
  |--display error--->|                      |               |                  |
  |(toaster/modal)    |                      |               |                  |
```

### Error Response Format

**Example 400 Bad Request:**
```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": [
    {"field": "title", "message": "Title cannot be empty"}
  ],
  "timestamp": "2026-04-01T14:30:25Z",
  "traceId": "0HN1GC7JG4M6V:00000001"
}
```

**Example 500 Server Error:**
```json
{
  "status": 500,
  "message": "Internal server error",
  "timestamp": "2026-04-01T14:30:25Z",
  "traceId": "0HN1GC7JG4M6V:00000001"
}
```

### Frontend Error Handling
```javascript
// Example Axios interceptor
try {
  const response = await api.post('/tasks', newTask);
  store.dispatch(createTaskSuccess(response.data));
} catch (error) {
  if (error.response?.status === 400) {
    // Show validation errors
    displayErrors(error.response.data.errors);
  } else if (error.response?.status === 401) {
    // Token expired → redirect to login
    redirectToLogin();
  } else if (error.response?.status >= 500) {
    // Server error → show generic error
    displayError('Something went wrong. Please try again.');
  }
}
```

### Logging Strategy
- **Application logs:** `logs/app-.log` (all events)
- **Audit logs:** `logs/audit-.log` (user actions)
- **Rolling daily:** New file each day, retain 6 days
- **Structured format:** JSON for easy log aggregation

### Evidence
- Exception handler: [Program.cs § try-catch block](../../../WBS_BE/src/WBS.API/Program.cs#L58-L84)
- Serilog config: [Program.cs § Serilog setup](../../../WBS_BE/src/WBS.API/Program.cs#L33-L45)
- Frontend: [router.tsx § error handling in Root component](../../../WBS_FE/src/router.tsx#L44-L60)

---

## Flow 6: Multi-Language Support (i18n)

### Initialization

```
Browser          i18next              Backend            Locale Files
  |                 |                    |                   |
  |--app.tsx------->|--init config       |                   |
  |                 |--check localStorage|                   |
  |                 |  (i18nextLng)      |                   |
  |                 |<--language code----|                   |
  |                 |--load locale-------|                   |
  |                 |--HTTP request------|--/locales/en/---->|
  |                 |                    |<--translation JSON-|
  |                 |--cache locale------|                   |
  |                 |<--ready----------- |                   |
  |--render app---->|                    |                   |
  | (with i18n)     |                    |                   |
```

### Runtime Language Switch

```
User              Component            i18next           Locale Files
  |                 |                    |                   |
  |--click lang---->|                    |                    |
  |(e.g., "Tiếng Việt")|          |                   |
  |                 |--changeLanguage--->|                    |
  |                 |  ("vi")            |--load /locales/vi--->|
  |                 |                    |<--translation JSON--|
  |                 |<--ready----------- |                    |
  |                 |--re-render with vi-|                    |
  |                 |<--DOM updated      |                    |
  |<--UI in Vietnamese---|         |                    |
```

### Locale Files Structure

```
WBS_FE/public/locales/
├── en/
│   ├── common.json      # Shared translations
│   ├── nav.json         # Navigation labels
│   ├── dashboard.json    # Dashboard page
│   ├── tasks.json       # Tasks page
│   ├── validation.json   # Error messages
│   └── ...
├── vi/
│   ├── common.json
│   ├── nav.json
│   └── ...
└── ...
```

### Evidence
- Entry point: [app.tsx lines 6-45](../../../WBS_FE/src/app.tsx#L6-L45)
- Configuration: HTTP backend loader
- Fallback language: `en` (localStorage default)
- HTML attribute sync: `document.querySelector('html')?.setAttribute('lang', ...)`
- Router: `/:lang` path parameter in routes

---

## Common Error Scenarios

### Scenario 1: Token Expired During Operation
```
1. User has valid token
2. Makes API request
3. Token expires (server rotates or time passes)
4. Backend returns 401 Unauthorized
5. Frontend interceptor:
   - Attempts token refresh
   - If successful: Retry original request
   - If failed: Redirect to login
```

### Scenario 2: Concurrent WBS Node Edit
```
1. User A edits WBS node title
2. User B also edits same node (simultaneous)
3. User A saves first → success
4. User B saves → 409 Conflict
5. Frontend:
   - Show error "This item was modified by another user"
   - Offer "Reload" to get latest version
```

### Scenario 3: Network Disconnection
```
1. User in WBS tree view
2. Network drops (offline mode)
3. Attempt to fetch children nodes → Timeout
4. Frontend retry mechanism (exponential backoff)
5. After N retries → Show error "Cannot load data"
6. User can:
   - Retry manually
   - Work offline (if local cache available)
```

---

## Performance Considerations

### Frontend Optimizations
- **Code splitting:** Route-based lazy loading
- **Virtual scrolling:** Tree component renders only visible items
- **Memoization:** React.memo for components, Redux selectors
- **Debouncing:** Form inputs, search queries (avoid excessive requests)

### Backend Optimizations
- **Database indexes:** On (project_id, parent_id), (assigned_to), (due_date)
- **Eager loading:** Include related entities (tasks, subtasks) in single query
- **Pagination:** Limit results for large datasets
- **Caching:** API responses for read-only data (if applicable)

### Logging Overhead
- **Structured logging:** JSON format is slightly heavier but more queryable
- **Audit log sampling:** Log all user actions, but consider sampling for very high-traffic operations
- **Log retention:** 6 days to balance storage vs. history

---

**Last Updated:** 2026-04-01  
**Evidence Source:** Phase 0-B Step 1 (`/setup.arch`)
