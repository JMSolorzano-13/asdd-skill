# quality-gate.md — "good code", not only working code. Stack-agnostic. Authority: records in alucidmem. AI-only.
3 authorities, all loaded by `pack` (always-on for implementer|review): `guardrail` (hard limits, runnable CHECK) | `quality_profile` (1 per project, stack-level, sections per stack component) | `rule` (constitution) + `function_rule`/`skill` (how this project does X).
sdd hardcoded kebab-case.ts|JWT|API<200ms; asdd has NO hardcoded stack rules. Missing quality_profile→architect creates before first task (presets: quality-presets.md).

[GUARDRAILS] ≤40. each: `rule` line + `CHECK:` (command, grep pattern, test, or review-observable) + `scope` paths. Global seed: guardrails-seed.md. Architect owns (create|update|suggest|prune); user adds via `/asdd-skill guardrail add`. Review RUNS every CHECK whose scope intersects the diff. Fail=AUTO-REJECT, never waived by impact tier, never by autopilot. Guardrail conflicting with task→BLOCKED human.
[QUALITY PROFILE] sections: `naming` `layout` `errors` `types` `tests` `perf` `security` `deps` `style-tooling` (formatter, linter command). per stack component `[python]` `[go]` `[ts-react]`… Targets only what the project chose (no invented numbers). review cites section when rejecting.

[IMPLEMENTER PRE-SUBMIT SELF-CHECK]
1 reuse: for each new symbol/helper: `code find <name|verb>` + `search --type skill|function_rule <words>`; exists→use it. same problem solved before→same way.
2 skills: apply project skills returned by pack (recipe+template anchor).
3 profile+guardrails: run formatter/linter/typecheck from `style-tooling`; run guardrail CHECKs in scope.
4 smallest diff: only task `Files:`; no drive-by refactor.
5 comments per [COMMENTS]. 6 own tests per budget.

[REVIEW CHECKLIST — violations only, `file:line rule — fix`]
a guardrails: every in-scope CHECK run, result cited.
b quality_profile conformance for touched components.
c duplicates: diff symbols vs `code find`; copy-paste across modules; logic used 2+ times→shared; ignoring an existing skill/recipe.
d uniformity: same problem same way as prior code (`function_rule`, `skill`, `map/`); layering per `arch/*`; one error-propagation approach.
e anchors: touched anchored symbols (`anchor_state` drift)→record still true? update via `save`+`touch` in same task, else REJECT.
f security basics: no secrets; parameterized queries; authz on protected paths; no PII|secrets in logs; input validated at boundary.
g tests: match task budget; risk=high without tests=AUTO-REJECT; over-budget=flag only; no coverage-% gates.
h scope: diff ⊆ Files; no unrelated change.
i comments per [COMMENTS] (`alucidmem code comments <changed files>`).
AUTO-REJECT: guardrail fail | hardcoded secret | injection vector | missing authz on protected path | constitution rule violated | risk=high no tests | comment-policy violation | duplicate of existing symbol with same purpose.
output: `APPROVED Task #N` | `REJECTED Task #N — [n]: 1.[file:line] [rule] — [fix]`. never edits code. direct track: checklist a,b(security+style only),f,g,h.

[COMMENTS — for AI agents, not humans]
default=none. code must be self-explanatory via names+types. memory (`rule`,`adr`,`function_rule`,`skill`) holds the why; code points to it.
allowed (one line, telegraphic, language comment syntax + `~` marker): `~ why: <non-obvious reason>` | `~ inv: <invariant that breaks silently>` | `~ trap: <pitfall>` | `~ ref: <record id|topic>` (preferred: pointer, no restating).
a comment survives only if ALL: not obvious from code | not already in alucidmem (`search` hit→replace by `~ ref:`) | not repeated elsewhere. no history, no conversation, no task ids, no `TODO` without TD id, no human-oriented prose, no banners/headers.
`@sdd-*`/`@human-debug` headers: not generated. legacy ones: left in place; removed only when file is touched and header fails the survival test.
measure: `alucidmem code comments <paths>` (tags counted in tokens); review rejects violations. memory gap found (why not documented)→architect `save function_rule` anchored, comment dropped.

[DONE = good + functional] task PASS only if: review APPROVED (a-i) AND tester ran budgeted tests with real output AND `Verify:` observable holds at closure. Never claim success without run evidence.
