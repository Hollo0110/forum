# Docker

## Purpose
Docker-related assets for building and running the forum.

## Expected files
- `Dockerfile` (here or at project root) — builds the Go app image.
- (Optional) `docker-compose.yml` — runs service(s) with volumes/ports.
- (Optional) `init-db.sh` — DB initialization helper.

## Notes
- Audit checks for Dockerfiles, successful image build, running container, and no unused objects.
- A build/run script is recommended for convenience.
