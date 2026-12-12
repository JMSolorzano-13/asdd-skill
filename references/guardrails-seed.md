# guardrails-seed.md — global starter guardrails. Architect copies relevant ones into the project (`gr/<slug>`), customizes scope, adds project-specific. Each = rule + runnable CHECK. ≤40 per project. AI-only.
Guardrail≠standard. Standard (constitution/profile)=how we write. Guardrail=hard limit never crossed; review runs the CHECK; fail=reject in every tier.

Format body: `rule: <1 line>` / `scope: <globs>` / `CHECK: <command|pattern|observable>` / `why: <1 line>`.

- `no-secrets`: no credentials, tokens, keys in code, config, logs, fixtures
  CHECK: `rg -n -i "(api[_-]?key|secret|password|token)\s*[:=]\s*['\"][^'\"]{8,}" <diff files>` empty; `.env*` untracked
- `no-env-read`: agents never read or print `.env*`, `*.pem`, `id_rsa`, `.ssh/`, `.aws/`
  CHECK: observable: no tool call touched those paths
- `sql-parameterized`: no string-built SQL
  CHECK: `rg -n "(execute|query)\(.*(\+|f\"|%s|\$\{)"` empty in diff
- `authz-on-protected`: every protected endpoint has an authz check
  CHECK: test per protected route returns 401/403 unauthenticated
- `prod-confirm`: no action against production env (deploy, migration, data write, cloud CLI) without: 1 detail of change+impact, 2 dry-run/preview with affected count, 3 explicit user "yes"
  CHECK: observable: confirmation present in transcript before command
- `no-destructive-ddl`: no DROP/TRUNCATE/destructive migration without backup note + rollback plan in plan
  CHECK: `rg -n -i "drop (table|column)|truncate"` in migrations ⇒ plan has `rollback:`
- `read-only-core`: files marked read-only (list per project) are never edited
  CHECK: `git diff --name-only` ∩ list = ∅
- `tests-not-skipped`: no skipped|deleted tests to pass a task
  CHECK: `rg -n "(skip|xit|\.only|pending)"` unchanged in diff
- `no-pii-logs`: no PII or secrets in logs
  CHECK: review of log statements in diff
- `deps-pinned`: new dependency versions pinned and recorded in `stack/main`
  CHECK: manifest diff ⊂ stack record
- `temp-files`: temporary test/debug files deleted before commit
  CHECK: `git status --porcelain` shows none
- `no-push`: no `git push`, force-push, or history rewrite unless user asks
  CHECK: observable
- `scope-only`: change limited to task `Files:`
  CHECK: `git diff --name-only` ⊆ Files

Project-specific examples: `read-only-core` list; `single-http-client` (only module X may call external APIs); `no-new-framework`; `db-access-only-via-repository`.
Pruning: architect removes guardrails with no violations and no relevance over N=10 closures (propose→director). Never grow past 40; merge instead.
