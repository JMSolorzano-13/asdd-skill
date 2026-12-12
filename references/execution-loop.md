# execution-loop.md — AUTOPILOT for implement→review→test→sentinel. Always on (ft=yes). AI-only.
Replaces sdd fast-track+epic-batch+peer-challenge as one mechanism. Inline in the epic context; subagents only per delegation.md. Goal: functional AND good code, proven by running.

[PER TASK]
1 @implementer: `pack role=implementer epic query`; `code find|outline` for reuse (anti-duplicate); code per quality-gate.md; budgeted tests (test-budget.md); run own tests quiet; commit `Task #N: <what> — <n> tests`; `handoff --role review --step ... --file ..`.
2 @review (automatic): quality-gate.md checklist. APPROVED→tester. REJECTED→implementer Fix Forward (budget `used` +1).
3 @tester: DEV `verify`; PASS→next task|closure; FAIL1→implementer f1; FAIL2→@sentinel. Result recorded as epic decision `T<n> PASS|FAIL DEV <verify> <pass>/<tot>`.
Loop continues without human unless [STOPS].

[GROUPS] (standard|full, default on) review+test once per group instead of per task: group=consecutive tasks in dep order, closes at 4 tasks | ~400 changed lines (first); risk=high solo; contract-defining task (API/DB schema/shared type/public interface) last in its group; same-module together; doubt→smaller. architect writes `Groups:` in tasks.
group flow: tasks k..m implementer-only (step `T<k>/<N> G<g> i/m`), no review/test between; last of group→review group diff (`git log --grep "^Task #"` range)→tester union of `verify`s+all Covers once (cap 2 min×tasks, max 8).
degradation (strict, one-way per epic): any REJECT|FAIL in a group→finish group (fix→re-review patched files→re-test failed), every later task per-task cycle; log `DEC batch degraded Gk`.
direct track: no groups. light tier single task groups ok.

[FIX FORWARD] never revert. new patch; commit `Task #N: Fix <review|test> #k — <desc>`; resubmit; re-run only failed tests + same-file neighbors; widen only if patch touched outside failed area.

[PEER CHALLENGE] risk=high tasks only, 1 round, inline, never a gate: architect→implementer `Challenge→impl:` ≤3 Qs (riskiest assumption? simplest path meeting DoD? what NOT test/build?); implementer→tester `answers:` ≤2 lines each | `tested:` | `not tested:`+why | `Challenge→tester:` ≤2 Qs; tester `Challenge verdict: accepted|gap:[1 item]` (gap=≤1 extra targeted check). Budget change only via architect (≤+2 tests or 1 verify step once/task), log `DEC peer`.
VERIFIER≠WRITER (medium|heavy, risk=high): review (and tester CERT) run by a different model tier when delegation available (delegation.md); else same model, fresh context via `pack`.

[SENTINEL] fails=2 same task same root cause→@sentinel (prompts/sentinel.agent): ONE pivot REFACTOR|REPLACE|RETHINK; `save adr adr/pivot-<id>-t<N>`; fails=0; architect updates tasks (re-evaluate Groups/Parallel); 3rd failure post-pivot→BLOCKED.

[STOPS — autopilot halts] G3 | G6 manual cert | BLOCKED (cycle.md) | budget exhausted. Everything else continues. manual cert: pause for that one confirmation, then resume (not a failure).

[WAVES] ≥2 independent tasks (`Parallel: Pn`, Files disjoint incl migrations, lockfiles, shared config, barrel/index; ≤3/wave) + delegation available→dispatch concurrently (delegation.md [WAVE]); else sequential.

[GIT] git repo present:
- standard|full: `git checkout -b spec/<id>-<slug>` at G1 end (lanes: branch given). per-task commits. closure: run test suite once as merge validation; `git merge --no-ff spec/<id>-<slug>` into base branch (checked out at invocation); log merge hash in epic decision; keep branch. lanes: coordinator merges (lanes.md).
- direct: commit on current branch.
- no git: skip branch/merge; `Files:` still tracked via epic `--file`. Guardrail CHECKs that need a diff use file lists or `rg` patterns instead.
Never push unless user asks.

[CONTEXT DISCIPLINE] quiet test output (failures only, tail ≤40 lines) | review diffs not whole files | no re-reading read files | targeted edits | after every role switch no re-pack unless context lost | ≥2 epics closed in a session (chain)→STOP with `RESUME: /asdd-skill continue` (fresh session reloads via pack).
[NEVER CHANGES] cycle order, Fix Forward, Sentinel, G3, G6, Gherkin scenarios still written+tested, Test Budget, file ownership, guardrail CHECKs.
