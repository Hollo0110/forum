# Database

## Purpose
SQLite database access layer.

## Expected files
- `sqlite.go` — open DB connection and configuration.
- `migrations.go` or `schema.sql` — table creation (users, posts, comments, categories, likes/dislikes, sessions).
- `queries.go` / repository files — SQL queries (CREATE/INSERT/SELECT present).
- `*_test.go` — DB/repository tests (recommended).

## Responsibilities
- Create and maintain schema.
- Provide safe query helpers (prepared statements).
- Map DB rows to models.
