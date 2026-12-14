# Server Command

## Purpose
Entry point for running the forum web server.

## Expected files
- `main.go` — initializes DB, routes, middleware, templates, and starts HTTP server.

## Notes
- Must handle configuration (port, DB path) safely.
- Ensure graceful handling of startup errors (DB open/migrations).
