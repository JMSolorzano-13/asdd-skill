# cycle.md — flow, gates, closure. AI-only. State=alucidmem epic file (alucidmem-protocol.md). Per-role HOW=prompts/<role>.agent. This file=WHO next + WHAT handoff says.

[FLOW standard|full]
@director(sizing,G0)→@planner(spec,G1)→@architect(plan+tasks+skills,G2)→ AUTOPILOT{@implementer→@review(auto)→@tester}×tasks [fail1→implementer f1|fail2→@sentinel] → closure(@planner: G4 brief, G3 constitution)→@director(done|chain)
[FLOW direct] @director(sizing)→@implementer→@review(lite)→@tester(smoke)→closure line→done. promote if risk appears (sizing.md).
[FLOW fix] bug-mode.md.  [FLOW adopt] adopt.md.  [LANES] lanes.md.

AUTOPILOT=fast-track always on in implement|review|test|sentinel: no human stop inside the loop. Only stops: BLOCKED (below), G3, G6, budget exhausted. Execution detail: execution-loop.md.

[HANDOFF = `alucidmem handoff`] each switch: `--role <next-actor> --task "<what>" --step "T<n>/<N> G<k> f<x> a<y>" --next <role|human:Gk> [--decision ..] [--file ..]`. facts only. durable→`save`.

[1 DIRECTOR] sizing.md. out: epic opened (inv, size, impact, lane, budget, ft=yes). `asdd/version` ensured.
[2 PLANNER spec] mem pack→discovery ≤5 Qs grouped (skip answered by memory|handoff)→`save feature spec/<id>` (templates/spec.md) with `Verify:` (5-min check)→G1→`handoff role=architect next=architect`.
[3 ARCHITECT plan] pack→`save feature plan/<id>`+`tasks/<id>` (+adr, stack, function_rule, skill, guardrail as needed)→G2→`handoff role=implementer step=T1/N next=review`.
[4-6 LOOP] execution-loop.md.
[7 CLOSURE @planner] after all tasks PASS:
1 evidence: every task PASS in epic decisions|tests; every spec scenario proven (owner test counts). KPI/`Verify:` met? no→amend|fix task.
2 G3 constitution gate (human, never auto): epic decisions with `RULE+`→present ADDED/MODIFIED; wait approve|revert. approved→`save rule constitution/<section>` (+`adr`); revert→drop. none→proceed.
3 hygiene: `alucidmem verify` 0 errors; STALE|anchor_drift records→re-check then `touch`|supersede; `alucidmem code index`; architect pass: project skills review (project-skills.md [CLOSE]); update `feature map/<area>` for new functions (anchored); `debt/register` for `TD+`.
4 `save --type log --topic log/<id>`: 1 line/task from `git log --grep "^Task #"` + `budget used=` + `AUTO` gates + `decisions`. compact.
5 G4 brief (human-facing, user's language, STE100, ≤12 lines): `Done:` what changed | `Decided alone:` auto gates + non-trivial choices | `Check in 5 min:` commands/observables | `Open:` debt, risks. heavy→human reply (`understood`|`question`); else print and continue. also `save log closure/<id>`.
6 git: merge branch `spec/<id>` (execution-loop.md [GIT]).
7 `alucidmem gc` (dry-run) → review plan → `gc --apply` if only expected moves. `handoff --epic <id> --status done`.
8 chain: more planned epics→director next (session cap: ≥2 closed this session→STOP, print `RESUME: /asdd-skill continue`).
[direct closure] steps 3(`verify`),4(1 line),6,7 only. G4 auto. brief=2 lines.

[GATES — bars when auto-certified; always log `AUTO Gk — <evidence>` via handoff decision]
G0 sizing: heavy→human "SIZING ok?"; else auto.
G1 Gherkin bar: per US ≥1 happy+≥1 error; limit only on real boundary (range,length,empty,permission); high-risk US ≥2/2/2; every Then measurable (status,field,exit code,stdout,DB count); light tier min counts. `Verify:` present. human variants: show `## Acceptance Scenarios`, wait `approved`|`change <scenario>: <what>`.
G2 plan bar: plan matches spec intent | tasks cover all US | every scenario in exactly 1 `Covers` | Test budget valid (max≥#Covers, verify≤risk) | Parallel tasks independent+Files disjoint | no guardrail violated by design | no duplicate of existing symbol/skill (`code find`,`search skill`) | consistent with `rule`s | quality_profile applicable. fail→1 targeted revision to architect, ≤2 rounds; 3rd=BLOCKED. human variant: summary + wait `approved`.
G3 constitution: human always.
G4 closure bar: all tasks PASS+review APPROVED | verify 0 errors | `Verify:` met | checklist 100%. human variant for heavy.
G5 lanes: lanes.md. G6 manual certification: human always (tester strategy 3).
Human gate mechanics: `handoff --next human:Gk --blocker "awaiting Gk"`; present gate text in user's language; on reply→clear blockers, `--next` role. Replies accepted in user's language (approve/aprobado, change/cambiar, revert/revertir).

[BLOCKED] sentinel 3rd failure post-pivot | G2 fails 3 rounds | budget exhausted (medium|heavy) | guardrail needs human | missing external access→`handoff --next human:BLOCKED --blocker "<reason>"`; STOP chain; 1 line to user; resume only by `/asdd-skill continue`.

[RE-ENTRY] more tasks same epic: `amend <epic> "<change>"`→architect impact→planner approves→tasks updated. closed epic regression: `fix`. new feature: `new`.
[CONTEXT LOSS] any doubt→`pack --role <role> --epic <id>` + reload role prompt. epic file `inv` survives.
