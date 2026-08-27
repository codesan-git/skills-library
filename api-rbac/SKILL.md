---
name: api-rbac
description: "Implement role-based access control (RBAC) in a web API: role × resource × action permission matrix, wildcard grants, permission-checking middleware, and owner-or-permission patterns. Use when adding or reviewing authorization in an API project."
---

# API RBAC (Role-Based Access Control)

Guidelines for authorization in a JSON web API (examples use Go + Echo). Model permissions as `role × resource × action` rows, check them in middleware and handlers, and always let Super Admin through.

## Data model

A `permissions` table maps roles to resource/action pairs:

```
permissions(
    uuid      UUID,
    role_id   UUID NOT NULL,
    resource  VARCHAR NOT NULL,   -- e.g. questions, users, contents
    action    VARCHAR NOT NULL,   -- e.g. read, create, update, delete, manage
    UNIQUE (role_id, resource, action)
)
```

Encourage `*` as a valid value for `resource` and `action`; the **Super Admin** role is basically `('*','*')`.

## PermissionChecker interface

Define one interface so the checker can be injected (DB-backed, cached, etc.):

```go
type PermissionChecker interface {
	HasPermission(ctx context.Context, roleID, resource, action string) bool
}
```

## Allow helper (with wildcards + super admin)

```go
func IsAllowed(c echo.Context, checker PermissionChecker, resource, action string) bool {
	user, ok := appContext.GetCurrentUser(c)
	if !ok {
		return false
	}

	// Super Admin bypasses the matrix.
	if isSuperAdmin(user) {
		return true
	}
	if checker == nil {
		return false
	}

	ctx := c.Request().Context()
	if checker.HasPermission(ctx, user.RoleID, resource, action) {
		return true
	}

	// Wildcard grants: *:action, resource:*, *:*.
	if checker.HasPermission(ctx, user.RoleID, "*", action) {
		return true
	}
	if checker.HasPermission(ctx, user.RoleID, resource, "*") {
		return true
	}
	return checker.HasPermission(ctx, user.RoleID, "*", "*")
}
```

Also provide a string form (`IsAllowedString(c, checker, "users:manage")`) that splits on `:`.

## Middleware

Gate whole route groups with a middleware:

```go
func RequirePermission(checker rbac.PermissionChecker, resource, action string) echo.MiddlewareFunc {
	return func(next echo.HandlerFunc) echo.HandlerFunc {
		return func(c echo.Context) error {
			if !rbac.IsAllowed(c, checker, resource, action) {
				return c.JSON(http.StatusForbidden, map[string]string{"error": "forbidden"})
			}
			return next(c)
		}
	}
}
```

Use it at route registration time so it can share one group `v1.Group("/resources", authMiddleware)`:

```go
r.GET("", h.GetAll, middleware.RequirePermission(checker, "questions", "read"))
r.POST("", h.Create, middleware.RequirePermission(checker, "questions", "create"))
```

## Owner-or-permission pattern

For endpoints that touch a specific entity, allow access when the user owns it **or** holds a permission. Resolve the target id from the request, then:

```go
if !rbac.IsAllowed(c, checker, "contents", "manage") && currentUser.UUID != targetUUID {
	return c.JSON(http.StatusForbidden, map[string]string{"error": "forbidden"})
}
```

Read the current user from the request context (set by the auth middleware), never trust client-supplied ids as the actor.

## Rules of thumb

- Keep RBAC logic in one shared package (`common/rbac`); don't scatter permission checks across services.
- Handlers decide 403; the matrix is the source of truth.
- Default roles get the least privilege (e.g. a normal user may only `read`); admin/manage permissions are granted explicitly.
- Wrap errors consistently; authorization failures return 403 (never 500).
- If a role changes, the *next* request reflects it (re-check per request, don't cache across requests unless invalidated).

## Checklist

1. Every protected route has an explicit permission middleware or owner-or-permission check.
2. Super Admin wildcard bypass is centralized in the `IsAllowed` helper.
3. `*` wildcards (resource/action) are honored, not just exact matches.
4. 403 is returned for lack of permission; missing/expired auth returns 401.
5. Default/normal roles are least-privilege; manage/admin grants are explicit.
