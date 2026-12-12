# quality-presets.md — STARTING POINTS for `quality_profile` (record `quality/stack`). One record per project, sections per stack component. Architect edits to project reality; delete what the project does not use. AI-only.
Template: templates/quality-profile.md. Fill `style-tooling` with real commands found in the repo.
Principle: rules must be verifiable (a command, a pattern, or an observable). No invented numeric targets: perf numbers only if the spec states them.

[generic] (always) 
- layout: one responsibility per file; modules small; public surface minimal; shared code in one place (search before adding).
- errors: explicit handling, no swallowed errors; errors carry context; one propagation style per project.
- tests: Test Budget (1 test/Covers scenario, lowest level); deterministic, isolated.
- security: no secrets in code|logs; validate input at boundaries; parameterized queries; authz on every protected path.
- deps: pin versions; add a dependency only when stdlib/existing deps cannot do it; record in `stack/main`.
- style-tooling: formatter+linter+typecheck run clean before submit.

[python]
- types: type hints on all public functions; no bare `Any` without reason; mypy|pyright clean if configured.
- layout: small modular functions; dataclass/pydantic for data shapes; no module-level side effects.
- errors: specific `try/except` (never bare `except`); raise typed domain errors.
- deps: `uv` for env/deps; `httpx` for HTTP and `polars` for data processing in NEW code unless project already uses others (stay consistent); Odoo connectivity via `odoorpc`.
- style-tooling: `ruff format` + `ruff check` (or project's), `pytest -q`.

[go]
- stdlib first; explicit `if err != nil` always, wrap with `%w` and context; no panics for control flow.
- format: `gofmt` mandatory; `go vet` clean; table-driven tests; small interfaces defined at the consumer.
- layout: `cmd/` entrypoints, `internal/` packages; no CGO unless justified (ADR).
- style-tooling: `gofmt -l .` empty, `go vet ./...`, `go test ./...`.

[ts-react]
- functional components; standard hooks (`useState`, `useEffect`) with correct deps; derived state computed not stored.
- types: strict TS; Props typed; no `any` (use `unknown`/specific); no non-null `!` without reason.
- styling: Tailwind utility classes; avoid separate CSS files; consolidate small components in one file when it keeps simplicity.
- errors: error boundaries for UI trees; fetch errors surfaced to user state, not swallowed.
- style-tooling: `tsc --noEmit`, eslint, prettier per project; tests per project runner.

[node-api] (if backend TS/JS) typed request/response boundaries; central error mapper; async errors always handled; no sync fs in handlers.
[rust] `cargo fmt`, `cargo clippy -- -D warnings`, `Result` propagation with context, no `unwrap` in non-test code without reason.
[gdscript|game] typed GDScript; signals over polling; one scene = one responsibility; no logic in autoload without ADR.
[sql] migrations forward-only with rollback note; no destructive DDL without guardrail confirmation; indexes justified by query.
