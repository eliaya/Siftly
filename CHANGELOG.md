# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [0.4.0] - 2026-12-13

### Added
- Folder browser in the Obsidian export settings (`GET /api/settings/browse`).
- `docker/docker-compose.apple.yml`: local stack for Apple's `container` runtime, run with `opossum`.
- `.dockerignore`, so host `node_modules`, `.env` and `*.db` files stay out of image builds.
- Compose variables `SIFTLY_PORT`, `SIFTLY_BIND`, `SIFTLY_IMAGE` and `SIFTLY_TAG`, all with defaults.
- Compose healthcheck on `/api/stats` that also passes when Basic Auth answers 401.

### Changed
- `docker/docker-compose.yml` passes API keys and Basic Auth settings through the environment, so a `docker/.env` file is no longer required. It works with both `docker compose` and `docker stack deploy`.
- CLI status now verifies that the CLI binary is available, not only that credentials exist.
- `docker/README.md`: documents the Apple container workflow and the new variables.

### Fixed
- Docker image build failed: `package-lock.json` was out of sync with `package.json` (missing `vitest`).
- `next build` type check failed: the X OAuth import passed `null` to the required `authorHandle` and `authorName` fields. It now defaults to `unknown` / `Unknown`, like the other import routes.
- `docker/README.md` referenced `dev.db` and the wrong volume name for backups; the database is `siftly.db` in volume `siftly_siftly_data`.
