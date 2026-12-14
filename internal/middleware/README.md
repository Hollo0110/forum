# Middleware

## Purpose
Reusable request middleware.

## Expected files
- `auth.go` — load current user from session cookie, protect routes.
- `logging.go` (optional) — request logging.
- `recover.go` (optional) — panic recovery to return 500 instead of crashing.

## Responsibilities
- Attach session/user context to requests.
- Enforce access control for registered-user-only actions.
