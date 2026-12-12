# adopt.md — `/asdd-skill init --adopt` ("adapt"). Existing project → asdd+alucidmem. Code and history preserved; structure added going forward. Opt-in, reversible. AI-only.
No forced migration. `.sdd-skill/` never modified or deleted by asdd. Never run sdd-skill and asdd-skill on the same epic at once.

[P0 PRE-FLIGHT]
1 `alucidmem version`≥0.2.0 else STOP (install: see README). 2 git status clean? (offer commit/stash; adopt writes only `.alucidmem/`). Not a git repo→say so once, continue; CHECKs must not rely on `git diff` (use `rg`/file lists/observables). 3 `alucidmem init --project <name>` (safe twice). 4 detect sources: `.sdd-skill/` | `.grill/` | `.gamedev/` | none.
[P1 IMPORT branch A — `.sdd-skill/` present]
1 `alucidmem import sdd .sdd-skill` (dry run) → show counts: records by type, epic from state.md, redactions. 2 user ok (light: auto; else 1 confirm) → `--apply`. 3 imported `main` epic idle with no task→`alucidmem update`/close it as done so it does not use a lane slot; keep only if it holds in-flight work.
3 imported active epic keeps its sdd id (e.g. `bug-002-w5k-...`) and role/next from state.md; `continue` resumes it under asdd (map unknown role→planner and re-pack). result mapping: context_ai→architecture | constitution+ADR split per `## ` section→rule+adr | TECH_STACK→stack | agents.md→reference | DEV_LOG,TECH_DEBT,decisions.log→log | specs/*/spec.md→feature | state.md→epic (active spec only).
4 gaps asdd needs that sdd never had: create `quality_profile` (infer from observed code+constitution; presets), seed `guardrail`s (guardrails-seed.md + any "never touch"/read-only rule found in constitution), `asdd/version`, `feature map/<area>` for top modules.
5 imported rules are law only after user reads them: present "N rules, M adrs imported" + 5 most binding rules; ask `ok`/`fix`. (constitution stays authoritative; no re-writing.)
6 `.sdd-skill/` stays as read-only archive; tell user they can stop using it; deletion is theirs.
[P1 IMPORT branch B — no `.sdd-skill/`] analysis:
1 `alucidmem code index` (coverage line) + scan manifests/README/CI → stack, patterns (naming, layering, errors, tests).
2 interview ≤8 Qs grouped (inspect first, ask only what code cannot say): purpose, users, done vs planned, deploy/envs (flag prod), biggest debt, areas never to touch, impact tier of this project.
3 write (all inferred records carry `source=inferred` in body until user confirms): `stack/main`, `arch/overview`+`arch/<module>` (top ≤6), `quality/stack` (observed conventions; if inconsistent, pick dominant and list deviations as debt), `constitution/*` as proposal (G3 human always: show rules, user approves→`rule` records), `gr/*` seeds + inferred, `fn/<module>.<name>` for ≤10 critical functions (anchored), `debt/register` from scan (TD-NNN; severity; never auto-create epics from debt).
4 `feature map/<area>` for top modules (anchored to entry symbols).
[P2 FINISH] `alucidmem verify` 0 errors; `status`; `save reference asdd/version`; print: records created, rules awaiting confirm, next `new "<desc>"`.
[P3 NO MANDATORY STABILIZATION EPIC] sdd forced spec-001-consolidate. asdd: optional. Existing code obeys new rules as touched (boy-scout, within task `Files:`); never retrofit whole codebase; never two standards (deviations listed in debt).
[from agrill] `.grill/plans/*` present→list plans; offer `from-grill`.
[RULES] adopt writes only `.alucidmem/` (+ nothing else); idempotent (rerun updates by topic_key); `import` redacts secrets; unknown dialect→import what parses, report skipped files; ≥1 gate: user confirmation of rules before they bind.
[ROLLBACK] delete `.alucidmem/` (git revert of the adopt commit); project code untouched.
