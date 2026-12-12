# direct.md — FAST PATH for trivial work. Read this file ONLY; do not load sizing/cycle/execution-loop/prompts. AI-only.
Principle (ODD "keep small work small"): size by comprehension, risk, diff-recoverability, never file count. Trivial runs inline: no subagents, no spec/plan/tasks docs, no epic, no gates, no adopt.
Target: turns ≤10, ≤30k fresh tokens. Anything heavier = wrong path → promote.

[ENTER — check BEFORE init/adopt/version/pack/prompts; ~3 tool calls max]
All true, else leave this file and follow SKILL.md ENTRY SEQUENCE:
1 C: the request names the change AND its place (file|function|config key), or ≤2 `rg`/`code find` calls locate it.
2 R=none: no auth/authz | money | data mutation/migration | schema | public contract (API, DB, shared type) | security | prod infra | destructive op | new external integration. Check the request AND the touched file.
3 D: another agent could resume from the diff + 1 line.
4 one area, ≤3 files expected (code+test+docs line).
5 no active epic touches the same files (`alucidmem epics` only if `.alucidmem/` exists).
Not a `fix` of an unknown cause: unknown cause = C=n → normal, use bug-mode.md.

[RUN]
1 ANNOUNCE one line, user's language: `size=trivial track=direct impact=<given|assumed client-small> — say "size X" to change`. Never wait. Never ask impact when not given: assume `client-small` (rigor never below guardrails/secrets).
2 CONTEXT minimum: read the file(s) to change, their test file, 1 neighbor for style. If `.alucidmem/` exists: ONE `alucidmem pack --role implementer --query "<words>" --budget 500` (guardrails + quality profile in scope). If absent: do NOT init/adopt (deferred, see below).
3 RED first when a test runner exists: one test per rule the user stated (accept AND reject/edge cases they named). Run it; it must fail for the right reason. No runner: write the Verify command (≤5 min, observable).
4 CHANGE minimal. Only what was asked. No breadcrumbs, no `@sdd-*` headers, comments only per quality-gate comment policy (default none). Reuse existing helpers (`rg` for the same logic first). Do not touch stale code you were not asked to touch: log it as debt in the final line.
5 VERIFY run the new tests + test file(s) of the touched code; run the project's full test command only if it is one command ≤2 min. Report real result. Not run = say "not run".
6 REVIEW-LITE (self, 6 checks, no records): diff ⊆ request | no duplicate logic | style matches neighbors | comment policy | in-scope guardrail CHECKs run (if pack returned any) | no secret/log noise.
7 CLOSE
   `.alucidmem/` exists: one record `alucidmem save --type log --topic log/<yyyymmdd>-<slug> --owner implementer --scope project` body 1 line `direct <what>; files=<n>; verify=<cmd result>`.
   `.alucidmem/` absent: write nothing in the project besides the code/tests.
   Final message ≤6 lines, user's language: change, test result, debt/assumptions, "run /asdd-skill init --adopt when you want specs, guardrails and project skills".

[PROMOTE → normal, announce 1 line, reuse the work done, then follow SKILL.md from the director sizing]
- R signal appears (any of the list above) | >3 files or >1 area | ≥2 failed verify/review after a fix | the request is ambiguous in a way that changes behavior (ask ONE question first; ambiguity that does not change behavior: state the assumption and continue) | budget exceeded (turns >10 or ~30k fresh tokens).

[NOT SKIPPED EVER] guardrail CHECKs present in memory | secrets rule | Fix Forward (never revert silently) | RED test when a runner exists | G3 constitution change (a direct task never edits the constitution; if it must → promote).

[DEFERRED ADOPT] Direct runs never create `.alucidmem/`. A standard|full task in a project without `.alucidmem/` runs `init --adopt` then (adopt.md). One adopt per project, paid by the first task that needs memory.
