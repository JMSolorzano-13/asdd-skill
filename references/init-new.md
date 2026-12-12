# init-new.md — `/asdd-skill init --new` (greenfield). AI-only.
Order matters: memory+quality foundation BEFORE the first task, so the first line of code already follows project rules.

[0] `alucidmem version`≥0.2.0 else STOP. `.alucidmem/` missing→`alucidmem init --project <name>`. git repo? absent→offer `git init` (never forced). `agrill` handoff present (`from-grill`)→use it instead of discovery.
[1 @director] ask impact tier of the PROJECT (sizing.md [1]); first epic sized normally. Save `reference asdd/version`.
[2 @planner DISCOVERY] ≤5 Qs grouped: scope(problem,users,KPI) | flow(happy,edge,constraints) | stack | envs (any production? → PECP guardrail) | external refs. skip what a handoff/records answer. Save `glossary` terms live.
[3 @architect FOUNDATION] (pack role=architect)
 a `stack/main`: exact versions (verify with the package manager, never from memory).
 b `quality/stack`: from quality-presets.md for chosen stack components; edit to project choices; ONE record, sections per component. formatter/linter/typecheck commands filled with real commands.
 c `gr/*`: seed from guardrails-seed.md filtered to the stack + project-specific (envs, read-only files); each with runnable CHECK.
 d `constitution/*` proposal: minimal rules (layering, error propagation, tests policy=Test Budget, naming from profile). G3 human→save as `rule`.
 e `arch/overview` (+ mermaid only if flow nontrivial), `feature map/<area>` skeleton.
 f project skills: none at start (project-skills.md [CREATE] needs ≥2 occurrences) unless user asks.
 g `alucidmem verify`.
[4 FIRST EPIC] `new "<first feature>"` flow (sizing→...). Initial scaffold counts as an epic (sized normal|major).
[5 OUTPUT] counts of records created; rules pending G3; next command.
[DOCS ON DEMAND] README/project docs are NOT auto-generated per epic. `/asdd-skill doc` renders DEV_LOG.md, TECH_STACK.md, ARCHITECTURE_ADR.md from `log`,`stack`,`adr` records (generated, marked "generated from alucidmem; edit records, not this file").
