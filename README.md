# Forum (Project Root)

## Purpose
Go web forum with registration/login, posts/comments, categories, likes/dislikes, filtering, SQLite, and Docker.

## Expected files / structure
- `go.mod` — Go module definition.
- `cmd/server/main.go` — app entry point.
- `internal/auth/` — registration/login/session/password logic.
- `internal/db/` — SQLite connection, migrations/queries.
- `internal/handlers/` — HTTP handlers/pages.
- `internal/models/` — domain models.
- `internal/middleware/` — auth/session middleware.
- `templates/` — HTML templates.
- `static/css/` — styles.
- `docker/` and/or `Dockerfile` — containerization assets.
- `README.md` — setup/run instructions.

## How it should work
- Users can register/login (email+username+password), sessions via cookies with expiration.
- Registered users can create posts/comments and like/dislike.
- Guests can view posts/comments and like/dislike counts.
- Filter posts by category, created posts, liked posts (last two for logged-in user).
- Use SQLite (at least one CREATE, INSERT, SELECT in code).
