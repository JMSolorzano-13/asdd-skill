# ARCHITECTURE_ADR — asdd-skill
Executive record of why. Not a tutorial.

## ADR-001 alucidmem is the only memory (2026-12-11)
Problem: sdd state lived in many files per project (state.md, active.json, lanes.json, baseline/*); loading cost ~5-13k tokens; external code graph was heavy and not portable.
Decision: all state and knowledge in `.alucidmem/` (files as truth, derived FTS index). Code layer built into alucidmem. codebase-memory removed.
Consequences: asdd cannot run without alucidmem. Resume cost drops ~88-90% (measured on replicas). One protocol for every role.
Alternatives: engram (reference only), codebase-memory (removed), hybrid (rejected: two memories).

## ADR-002 Sizing before process (2026-12-11)
Problem: all work went through the same ceremony or the user picked a lane by hand.
Decision: @director asks impact once, derives size from comprehension, risk surface, diff-recoverability; track direct|standard|full; gates by impact tier.
Consequences: small work cheaper; risk surface always lifts size; G3 and G6 human in every tier.
Alternatives: file-count heuristics (rejected: wrong proxy), always-full (rejected: cost).

## ADR-003 Autopilot execution with a good-code gate (2026-12-11)
Decision: implement/review/test/sentinel always autopilot. Quality = guardrails (runnable CHECK) + one quality profile + rules + skills. Review automatic inside the loop.
Consequences: fewer interruptions; quality enforced by checks, not by human reading each step; autopilot stops only on BLOCKED, G3, G6, budget.
Risk: weak CHECKs give false confidence -> guardrails need runnable checks; review reports cite records.

## ADR-004 Project skills owned by architect, approved by director (2026-12-11)
Decision: per-project recipes as `skill` records with mandatory CHECK and exemplar anchor; cap 12; loaded by pack.
Consequences: homologated code, fewer duplicates. Risk: skill drift/contradiction -> single owner, anchors, closure review.

## ADR-005 Lanes are an agent decision (2026-12-11)
Problem: sdd lanes needed manual commands and were never used.
Decision: director decides inside sizing using a deterministic preflight; max 4; context isolation mandatory; state in alucidmem epics; humans gate only heavy tiers.
Consequences: removed id ranges, merge drivers, lanes.json. Residual risk: semantic merge conflicts (suite validation).

## ADR-006 Comments are for AI agents (2026-12-11)
Decision: default none; `~ why|inv|trap|ref` one-liners only if not in memory; `@sdd-*` headers not generated.
Consequences: lower token cost per file; knowledge lives in anchored records.

## ADR-007 Model tiers abstract (2026-12-11)
Decision: tiers director/worker/verifier; per-tool persona files map to models; failure = inherit.
Status: mapping unverified per tool; correctness independent of it.
