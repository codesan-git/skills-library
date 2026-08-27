---
name: api-modular
description: "Build and extend web APIs (Go + Echo) using a NestJS-style modular layout (dto/entity/repository/service/handler/module) with clean dependency injection. Use when creating modules, endpoints, repos, or services in an API project."
---

# API Modular Structure

Follow this structure when working on Go web APIs built with [Echo](https://echo.labstack.com/) that use the modular, NestJS-inspired layout. It keeps handlers thin, business logic in services, and SQL in repositories.

## When to use

- Creating a new feature module (e.g. `posts`, `orders`, `files`)
- Adding or extending endpoints, services, or queries in an existing Echo project
- Reviewing code to check it follows the modular conventions below

## Module layout

Each feature lives in its own package under `internal/modules/<module>/` with one file per
layer: `dto.go`, `entity.go`, `repository.go`, `service.go`, `handler.go`, `module.go`
(NestJS mapping: module→Module, controller→Handler, service→Service, repository→Repository,
entity→Entity, dto→DTO). Full mapping table + complete worked example: `udl-api` skill
§22–29 and §43–246.

## Layering rules (hard rules)

- **Handlers stay thin**: bind/validate → call service → return response. No SQL, no business logic.
- **Business logic lives in services** (validation rules, cross-entity logic, formatting).
- **SQL only in repositories**. Queries are never embedded in services or handlers.
- **No global state** for repos/services. Wire dependencies via constructors (dependency injection).

## Typical module files

Full code examples for every layer (entity → dto → repository → service → handler → module,
plus registration) live in the `udl-api` skill §43–246. The conventions that matter when
writing any layer:

### dto.go — shape + validate requests

Use `*string` for optional/partial fields so "not provided" (`nil`) is distinguishable from
"set to empty". Validate with `go-playground/validator` tags; Echo's validator runs via
`c.Validate(req)`.

### repository.go — SQL only

- Filter soft-deleted rows with `deleted_at IS NULL`.
- Return `nil, nil` when a single-row lookup finds nothing (`pgx.ErrNoRows`), and let the handler map it to 404.
- Return `nil, err` only for real errors; wrap with context: `fmt.Errorf("create post: %w", err)`.
- Use `pgx.CollectRows(rows, pgx.RowToStructByName[T])` for list queries.

### service.go — business logic

Validation that depends on existing data or cross-entity rules belongs here (e.g. "can't switch type while children exist").

### handler.go — thin HTTP layer

- Read the authenticated user from context via the app's `GetCurrentUser` helper, not by parsing the token by hand.
- Echo route params: `c.Param("uuid")`; query params: `c.QueryParam("page")`.
- If the service returns `nil, nil`, reply `404`; if it returns a wrapped error, map it (a `switch errors.Is(err, ErrX)` helper keeps this tidy).

### module.go — wire + register routes

`NewModule(database)` constructs repo → service → handler and returns `Module{Handler}`;
`RegisterRoutes(v1, authMiddleware)` adds the routes. Register the module in root
`internal/app/module.go` and call `RegisterRoutes` in `internal/app/router.go`.

## Patterns that make this clean

- **Constructor injection everywhere** — `NewX(deps ...)` returns the struct; no globals, easy to test.
- **Consistent error envelope** — pick one helper package (e.g. `response.OK(...)`, `response.NotFound(...)`) and use it across all handlers. Don't return raw strings.
- **Partial updates** — use `COALESCE($n, column)` in the UPDATE so omitted fields keep their value, and top-level pointers in the DTO to detect omissions.
- **DB conventions** — primary keys via `uuidv7()`, plus `created_at`/`updated_at`/`deleted_at`, soft delete (`deleted_at IS NULL`), goose migrations with both `-- +goose Up` and `-- +goose Down`.
- **Ownership checks** — for owner-or-admin endpoints, check the route's target vs the current user, e.g. `if currentUser.UUID != targetUUID && !allowed { 403 }`.

## Checklist before finishing

1. `go build ./...` and `go vet ./...` pass.
2. New modules are registered in `internal/app/module.go` and `internal/app/router.go`.
3. Migrations have both Up and Down sections.
4. SQL filtered by `deleted_at IS NULL` where soft delete is used.
5. New endpoints documented in the project's README/API docs.
