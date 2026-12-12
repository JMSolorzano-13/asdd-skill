# delegation.md — subagents + model tiers. AI-only. Default: inline. Delegate only for a named reason.
Reasons (ODD): (1) exploration/read-heavy search (2) parallel writers on disjoint Files (wave|lane) (3) context backup: lane/epic isolation (4) independent verifier at risk=high. Small tasks never delegated. Dispatch overhead>benefit→inline.

[TIERS — abstract, skill never names models]
director: strong. sizing, planner, architect, sentinel, lane coordination, G2 self-certification.
worker: cheap/fast. implementer on bounded tasks, test running, exploration, quality-gate self-check.
verifier: strong, ≠ model that wrote the change. review + CERT at risk=high (medium|heavy tier).
mapping tier→model: per-tool persona files (`references/agents/`), edited by the user. Unknown mapping→inherit parent model.
Rules: strong model directs, plans, verifies; cheap model implements bounded tasks and filters with code (grep, scripts, `code find`) before using AI. Verifier never the writer's model at risk=high; unavailable→same model, fresh context via `pack`, log `DEC verifier=self`.

[ADAPTERS — tool→mechanism] (agent knows its own harness; no flag). Use only own row; failure→inherit/inline silently, 1 log line `DEC delegate fallback`.
| tool | spawn | model control |
|---|---|---|
| claude-code | Task(subagent_type:"asdd-worker"\|"asdd-verifier"\|"subagent-general", prompt) | `model:` in `~/.claude/agents/<name>.md` (aliases sonnet\|opus\|haiku\|inherit) |
| cursor | Task tool with agent name `asdd-worker`\|`asdd-verifier` (or `subagent-general`); if absent, explicit `@asdd-worker` in prompt | `model:` in `~/.cursor/agents/<name>.md`; Task `model` param only if the user allows |
| opencode | subagent_type:"general" (custom names rejected); paste persona text first | model fixed by opencode agent config; else inherit |
| grok-build | task/subagent tool with `model` param if offered | param only when user asks; else inherit |
| antigravity | invoke_subagent("subagent-general", prompt); workspace `inherit`, never `branch`; wait for result, never do its work inline meanwhile | inherit |
| copilot | task(agent_type:"subagent-general", prompt); sync only | inherit |
STATUS: tier→model control per tool is a design target; verify per tool with the spike in README [Model tiers]. Until verified, behavior=inherit; correctness never depends on it.

[PERSONAS] `references/agents/asdd-worker.md`, `asdd-verifier.md` (copy to the tool's agents dir; `model:` default `inherit`; edit to a cheaper/stronger model).

[WAVE — parallel implementer tasks inside one epic]
valid: ≥2 tasks `Parallel: Pn`, ≤3/wave, no dependency either way, Files disjoint. architect marks; G2 verifies.
dispatch ALL in one message, join. prompt minimum: role file `prompts/implementer.agent` + `Task #N` + epic id + `pack` command + "follow [WORKER]".
worker: does full task per implementer prompt (code, own budgeted tests, quiet run). does NOT: git commit/add, `handoff`, touch files outside `Files:`. returns ≤6 lines: `Task #N | files: [..] | tests: n/max pass|fail | debug: [err→file:line|none] | blockers: [..]`.
join (dispatcher serializes): worker files ⊄ Files or overlap→redo sequentially | failed tests→fix inline | per task in order `git add <files>`+commit `Task #N: ...` | `handoff` as normal | `code index` once.

[LANE ISOLATION] lane subagent=bound to `--epic`, does its whole loop (execution-loop.md) incl. its own handoffs and commits on its branch; returns `epic <id> ready|blocked <reason>` only. Coordinator never reads its chat.
[EXPLORATION] worker returns facts as 1 record-ready block (≤20 lines); director saves durable parts.
[NEVER] subagent edits project-scope records; subagent opens gates; subagent spawns subagents; delegation changes cycle or gates.
