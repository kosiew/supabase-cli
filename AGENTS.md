# Supabase CLI agent guidelines

This repository hosts the Supabase CLI. The notes below capture the essential background you need to contribute effectively, followed by the day-to-day rules to observe for any change.

## Architecture cheat sheet
- **Entry point & command wiring**: `main.go` only calls into `cmd/`, which houses the Cobra command tree. Each file under `cmd/` maps closely to a CLI verb and typically delegates to a package under `internal/` for the implementation. Commands grouped with `GroupID` `management-api` call Supabase's hosted APIs and require authentication handled in `cmd/root.go`.
- **Domain logic**: `internal/` is the home for command implementations. Subdirectories mirror CLI surface areas (`start`, `db`, `functions`, `migration`, `projects`, etc.) and compose helper layers in `internal/utils` (configuration, Docker orchestration helpers, file-system wrappers) plus shared flag parsing in `internal/utils/flags`.
- **Reusable libraries**: `pkg/` contains versioned modules that we ship for downstream reuse (API client, SQL diffing, migration tooling, queue helpers). Code here must remain importable; avoid depending on CLI-only globals.
- **Local stack orchestration**: Packages like `internal/start`, `internal/services`, and `internal/db` build Docker container definitions programmatically (instead of docker-compose YAML). They rely heavily on `github.com/docker/docker` and IDs computed in `internal/utils/config.go`. Understanding this flow is key when touching local dev commands.
- **Remote management flows**: Supabase Management API clients live in `pkg/api` and are generated via `go generate` directives in `main.go`. CLI commands hitting remote services often pass through `internal/orgs`, `internal/projects`, `internal/functions/deploy`, etc., which layer retries, progress UI (Charm Bracelet TUI packages), and sentry instrumentation.
- **Config & state**: User projects store config in `supabase/config.toml` parsed by `pkg/config`. Runtime secrets and overrides are usually read from `.env` files via `internal/utils/env`. Flags parsing loads config/profile data early in `cmd/root.go` before executing subcommands.
- **Packaging**: Go is the source of truth. The `package.json` + `bin/supabase` setup only downloads and executes the platform-specific Go binary. Release automation pulls from `main` and `develop` branches with semantic-release configuration in `package.json`.

## Developer workflows
- **Bootstrap & smoke tests**: Use `go run ./main.go <command>` while iterating. For end-to-end flows, run `supabase init`, `supabase start`, and `supabase status` against a sample project; Docker must be available locally.
- **Management API fixtures**: Integration-style tests live under `internal/testing/apitest`. They rely on test helpers in `internal/testing/helper` that stub HTTP requests with `h2non/gock`. Follow those patterns when adding new API-facing commands.
- **Configuration fixtures**: For FS-dependent code, prefer the in-memory `afero` file system from `internal/testing/fstest` rather than touching the real disk.
- **Code generation**: If API schemas change, run `go generate ./...` (or specifically `go generate ./pkg/api`) to refresh generated clients. Remember to check in updated `pkg/api` files.
- **Docs regeneration**: When CLI flags or help text change, run `go run docs/main.go > cli_v1_commands.yaml` and propagate updates into `docs/` as needed.
- **Common testing targets**: `go test ./... -race -count=1` is the baseline. Docker-heavy packages sometimes guard tests behind build tags or skip when Docker is unavailable—mirror existing test guards.

## Code conventions & linting
- Go sources must be formatted with `gofmt`/`goimports`. Running `golangci-lint run --fix ./...` or `go fmt ./...` on the packages you touch keeps formatting and imports tidy.
- Run `golangci-lint run ./...` before submitting work and resolve issues that affect the code you modified.
- Execute `go test ./... -race -count=1` (or, at minimum, target the affected packages) before handing off changes. Strive to maintain or improve coverage when adding functionality.
- If new dependencies are added or existing ones are removed, run `go mod tidy` so the module files stay clean.

## CLI behaviour & docs
- When you change user-visible CLI commands, flags, or help text under `cmd/`, regenerate the reference output with `go run docs/main.go > cli_v1_commands.yaml` and update downstream docs under `docs/` if needed.
- Keep examples in `examples/` and documentation in `docs/` consistent with the behaviour of the CLI.

## General
- Do not edit generated artifacts inside `bin/` or `node_modules/` directly; regenerate them via the existing tooling when necessary.
- Shell scripts should remain POSIX compliant unless they already require bash; match the current shebangs.
