---
name: api-auth
description: "Implement authentication in a web API: bcrypt password hashing, short-lived JWT access tokens, hashed refresh tokens with rotation (HttpOnly cookie + body fallback), and login/refresh/logout flows. Use when adding or reviewing auth in an API project."
---

# API Authentication

Guidelines for a practical, secure auth setup for JSON web APIs (framework-agnostic; examples use Go + Echo). The goal: short-lived access tokens, revocable refresh tokens, and no raw secrets stored in the database or sent repeatedly.

## Core flow

```
Login        → verify credentials → issue { access_token, refresh_token, expires_at }
Refresh      → present refresh token (cookie or body) → validate, revoke old, issue new pair
Logout       → revoke the refresh token
Access token → Authorization: Bearer <access_token> on protected routes
```

## Password handling

- Hash with **bcrypt** (cost ≥ default). Never store plaintext.
- Compare with a constant-time bcrypt compare.
- Guard against empty passwords.

```go
func HashPassword(password string) (string, error) {
	if password == "" {
		return "", fmt.Errorf("password cannot be empty")
	}
	hashed, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
	if err != nil {
		return "", fmt.Errorf("hash password: %w", err)
	}
	return string(hashed), nil
}

func ComparePassword(password, hash string) bool {
	return bcrypt.CompareHashAndPassword([]byte(hash), []byte(password)) == nil
}
```

## Access token (JWT)

- Short-lived (e.g. 15m–24h), signed HS256 with a server secret from env.
- Claims: `sub` (user uuid), plus whatever the middleware needs (e.g. `email`, `role_id`), `iat`, `exp`.
- Never put sensitive claims beyond identity/role.

```go
claims := jwt.MapClaims{
	"sub":     user.UUID,
	"email":   user.Email,
	"role_id": user.RoleID,
	"iat":     time.Now().Unix(),
	"exp":     time.Now().Add(expiry).Unix(),
}
token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
signed, _ := token.SignedString([]byte(secret))
```

## Refresh token

- **Opaque random value** (not a JWT): 32 random bytes hex-encoded.
- Sent to browsers as an **HttpOnly cookie**; allow a **request-body fallback** for non-browser clients.
- **Store only its SHA-256 hash** in the DB, with `user_id`, `expires_at`, `revoked_at`.
- **Rotate on every refresh**: revoke the old token, issue a new pair. This bounds the blast radius if a token leaks.
- Logout revokes by hash.

```go
func HashToken(token string) string {
	hash := sha256.Sum256([]byte(token))
	return hex.EncodeToString(hash[:])
}
```

```
refresh_tokens(
    uuid        UUID PRIMARY KEY,
    user_id     UUID NOT NULL,
    token_hash  VARCHAR NOT NULL UNIQUE,  -- SHA-256 of the raw token
    expires_at  TIMESTAMP NOT NULL,
    revoked_at  TIMESTAMP,
    ...
)
```

## Login / refresh / logout service rules

- Login: lookup by email → check password/active/banned → issue pair.
- Use the **same error** for "unknown email" and "wrong password" to avoid user enumeration (`invalid email or password`).
- Refresh: find by hash → reject if revoked or expired → revoke old → issue new pair.
- Never log or return refresh tokens.

## JWT validation middleware

```go
func JWTMiddleware(secret string) echo.MiddlewareFunc {
	return func(next echo.HandlerFunc) echo.HandlerFunc {
		return func(c echo.Context) error {
			header := c.Request().Header.Get("Authorization")
			parts := strings.SplitN(header, " ", 2)
			if len(parts) != 2 || !strings.EqualFold(parts[0], "bearer") {
				return c.JSON(http.StatusUnauthorized, map[string]string{"error": "unauthorized"})
			}

			token, err := jwt.Parse(parts[1], func(t *jwt.Token) (interface{}, error) {
				if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
					return nil, echo.NewHTTPError(http.StatusUnauthorized, "invalid signing method")
				}
				return []byte(secret), nil
			})
			if err != nil || !token.Valid {
				return c.JSON(http.StatusUnauthorized, map[string]string{"error": "invalid or expired token"})
			}

			claims := token.Claims.(jwt.MapClaims)
			c.Set("user_uuid", claims["sub"])
			return next(c)
		}
	}
}
```

- Reject unknown signing algorithms (the `SigningMethodHMAC` check above) to prevent algorithm-confusion attacks.
- Put the parsed user (uuid, email, role) into the request context; handlers read it from there, not by re-parsing the token.

## Checklist

1. Passwords bcrypt-hashed; refresh tokens stored as SHA-256 hashes (never plaintext).
2. Access tokens short-lived; refresh tokens rotated on refresh and revocable on logout.
3. Refresh token delivered via HttpOnly cookie; body fallback for non-browser clients.
4. Constant-time responses that don't leak which field was wrong (same message for unknown user vs bad password).
5. Protected routes reject missing/malformed/expired tokens with 401.
