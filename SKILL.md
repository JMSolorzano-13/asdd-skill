---
name: asdd-skill
description: >
  Adaptive Specification-Driven Development (ASDD) orchestration skill. Trivial work runs a
  light inline fast path with no memory needed; standard and full work require alucidmem
  (.alucidmem/) as the only memory. Use whenever the user mentions /asdd-skill, asdd,
  .alucidmem/, alucidmem, @director, @planner, @architect, @implementer, @review, @tester,
  @sentinel, sizing a task (POC/MVP/production impact), project skills, lanes, or wants to
  start a new project or adapt an existing one with agentic spec-driven development, resume work
  across IDEs (Cursor, Claude Code, Antigravity, OpenCode, Grok Build), fix a bug reproducing
  it first, or turn an agrill-skill plan into code. Sizes every task (direct, standard, full),
  runs implement-review-test-sentinel on autopilot with a built-in good-code gate, and keeps
  state in alucidmem files, never in chat history. Trigger even on "continue", "resume",
  "what's next" when a .alucidmem/ folder is likely present.
skill_version: 0.2.0
---

# ASDD Skill — Adaptive Spec-Driven Development
Polymorphic agent system, IDE-agnostic. Sole memory = `.alucidmem/` via `alucidmem` (CLI or MCP). Chat history irrelevant. No state.md, no copied prompts. Fix Forward, never revert. Implement only what the spec says. Functional AND good code, proven by running.
[STYLE] agent-facing text (records, handoffs, prompts, logs): telegraphic English, key=value, no filler/emojis. Human-facing (user's language, ASD-STE100: ≤20 words/sentence, active voice): sizing line, gate prompts, closure brief. Canonical enum values stay English.

## FAST PATH FIRST (ODD: keep small work small)
Before the entry sequence, for `new "<desc>"`, `fix "<symptom>"` or free text: if the request is plainly trivial (change and place named, no risk surface, ≤3 files, no active epic on the same files) → read ONLY `references/direct.md` and run it inline: no init/adopt, no pack of 7 roles, no spec/plan docs, no subagents, no gates. RED test first, verify, review-lite, 1 log line. Any doubt or risk signal → continue below (promotion rules in direct.md). Everything else below applies to standard|full.

## ENTRY SEQUENCE (every invocation, non-direct)
0 **alucidmem:** `alucidmem version` ≥0.2.0 else STOP, print install lines (README). Missing `.alucidmem/` → offer `init --new` | `init --adopt`. Use MCP tools if present, else CLI (alucidmem-protocol.md).
1 **Version (passive):** `get asdd/version`; `skill_v` < `skill_version` → 1 line `asdd v[Y] available; /asdd-skill update`. ≤1×/session.
2 **Resume:** `alucidmem epics`. One active epic → bind to it. Several (lanes) → coordinator view as @director unless `--epic <id>` given. None → wait for command.
3 **Announce (exact, English):** `asdd | epic <id> | role <r> | task <t> | step <s> | size/impact`
4 **Context:** `alucidmem pack --role <role> --epic <id> --query <task words>`; load `references/prompts/<role>.agent` once per session per role. Context loss/compaction/new session → repeat 4.
5 **Execute inline.** Subagents only for the reasons in delegation.md.

## COMMANDS (prefix `/asdd-skill`)
```
init --new                         # greenfield foundation (init-new.md)
init --adopt [--from-sdd]          # adapt an existing project; imports .sdd-skill/ if present (adopt.md)
new "<desc>" [--epics a,b,..]      # @director sizes → direct|standard|full; may open lanes (sizing.md, lanes.md)
fix "<symptom>"                    # bug: reproduce first, regression test (bug-mode.md)
from-grill <plan> [<epic>..]       # consume an agrill-skill handoff (sizing.md [9])
continue | status                  # resume from alucidmem epic state | show epics, lanes, gates pending
amend <epic> "<change>"            # spec change on an open epic
guardrail add "<rule>"             # user adds a guardrail; architect adds CHECK (quality-gate.md)
skill list | propose "<recipe>" | retire <name>    # project skills (project-skills.md)
doc [dev-log|stack|adr|spec <id>]  # render human docs from records on demand; never automatic
verify | gc [--apply]              # alucidmem health and safe cleanup
lanes status | lanes abort <id>    # emergency only; lanes are agent-decided
update                             # additive migration of project records to this skill version
```
Other triggers: "continue", "what's next", "resume" → `continue`.

## CORE FLOW — cycle.md, execution-loop.md
@director(sizing) → @planner(spec) 🔵G1 → @architect(plan+tasks) 🔵G2 → **AUTOPILOT** { @implementer → @review(auto gate) → @tester } × tasks [fail¹→implementer | fail²→@sentinel] → closure @planner 🔵G3 constitution, G4 brief.
Tracks by size: **direct** (trivial: fast path, direct.md: no spec docs, no adopt; RED test→change→verify→review-lite→1 log line) | **standard** (normal) | **full** (major: + peer challenge, CERT).
Gates by impact tier (sizing.md [5]): light(poc,mvp) all auto | medium(client-small) G1 human only if high-risk US | heavy(prod,client-large,strategic) G0,G1,G2,G4,G5 human. **G3 constitution and G6 manual certification are human in every tier.** Autopilot (implement/review/test/sentinel) is always on; it stops only on BLOCKED, G3, G6, budget exhausted.

## WHAT MAKES CODE "GOOD" — quality-gate.md
Authorities in memory: `guardrail` (hard limits, runnable CHECK) · `quality_profile` (1 per project, stack level) · `rule` (constitution) · `function_rule`/`skill` (how this project does X). Implementer self-checks reuse (`code find`) before writing; @review (automatic) runs guardrail CHECKs and rejects duplicates, profile violations, comment-policy violations. Comments are for AI agents: default none; `~ why|inv|trap|ref:` one-liners only when not already in memory. `@sdd-*` headers are not generated.

## PROJECT SKILLS — project-skills.md
@architect creates and maintains per-project recipes as `skill` records (needs `CHECK:` + exemplar anchor + no-duplicate proof); @director approves; cap 12; loaded by `pack`, never all. Homologates code, kills duplicates.

## LANES — lanes.md
Up to 4 concurrent epics. @director decides inside sizing (preflight → INDEPENDENT pairs → parallel with context isolation; else sequential). Epic state = alucidmem active epic (cap 4, 800 tok). Humans do not type lane commands.

## BUDGET + SIZING — sizing.md
Impact (poc|mvp|prod|client-small|client-large|strategic) asked once, one line. Size from comprehension, risk surface, diff-recoverability (never file count). Budget per epic: `rounds` + advisory `tok`; exhausted → stop and escalate.

## FILES
```
.alucidmem/{active/<epic>.md, context/<type>/<id>.md, archive/, index/(ignored), config}   # project (alucidmem)
references/{direct (fast path), alucidmem-protocol, sizing, cycle, execution-loop, quality-gate, project-skills, lanes, delegation, test-budget, bug-mode, adopt, init-new, commands, quality-presets, guardrails-seed}.md
references/prompts/{director,planner,architect,implementer,review,tester,sentinel}.agent
references/templates/*  references/agents/{asdd-worker,asdd-verifier}.md
```
Project docs (`DEV_LOG.md`, `TECH_STACK.md`, `ARCHITECTURE_ADR.md`) are rendered on demand by `doc` from `log`, `stack`, `adr` records. No parallel hand-maintained copies.

## NEVER CHANGES
Gherkin scenarios written and proven by tests · Test Budget · Fix Forward · Sentinel · G3 + G6 human · guardrail CHECKs never waived · file ownership (records have an owner) · `.alucidmem/` edited only through alucidmem · no secrets in memory · no codebase-memory dependency · sdd-skill and grill-skill untouched; coexist without both running one epic.

Begin: `/asdd-skill init --new` | `/asdd-skill init --adopt` | `/asdd-skill new "<what>"` | `/asdd-skill continue`.
