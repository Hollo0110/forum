# HTTP Handlers

## Purpose
HTTP handlers for forum pages and actions.

## Expected files
- `auth_handlers.go` — register/login/logout.
- `post_handlers.go` — list/create/view posts.
- `comment_handlers.go` — create/list comments.
- `like_handlers.go` — like/dislike posts/comments.
- `filter_handlers.go` or filter logic in post handlers.
- `errors.go` — 400/404/500 responses.
- `*_test.go` — handler tests.

## Responsibilities
- Enforce permissions (guests read-only).
- Validate form inputs.
- Use correct HTTP methods and status codes.
