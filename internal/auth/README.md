# Authentication

## Purpose
Authentication and session-related logic.

## Expected files
- `register.go` / `login.go` — credential validation and user creation/auth.
- `session.go` — cookie/session creation, lookup, expiration.
- `password.go` — password hashing/verification (bcrypt recommended; bonus in subject).
- `*_test.go` — tests for auth/session utilities.

## Responsibilities
- Enforce unique email/username rules per DB constraints.
- Store sessions with expiration (UUID optional bonus).
- Protect routes that require a logged-in user.
