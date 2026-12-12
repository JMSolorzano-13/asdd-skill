# DEV_LOG — asdd-skill
Reverse chronological. Max 10 lines per entry.

## [2026-12-12] - Bulk adopt of 11 sdd projects (+ closure of 3 specs)
Changes:
- sdd closed by user attestation: code_iopendeployer (spec-015, bug-010), tequitl-sat-documents (bug-001), sprint-swiftbar (active.json normalized)
- adopted via `import sdd` + gap-fill (quality/stack, gr/*, map/*, stack/main, arch/overview, asdd/version): skill_set_local_connectivity, sprint-swiftbar, go-sat-carta, solucioncp, inmoba, tequitl-sat-documents, tequitl, bevy-tetris, chrome_ext_xml_pdf, raycast-brave-opener, iopendeployer20. Records 42-131 each; guardrails 12-24
- friction folded into adopt.md FIELD NOTES (topic names, silent import skips/truncation, non-git CHECKs, save stdin, code index limits)
Validation: `alucidmem verify` exit 0 in 10/11; iopendeployer20 only warning context_oversized (72k>60k). Rules imported await user confirmation.

## [2026-12-11] - v0.2.0 beta: fast path for trivial work (ODD keep-small-work-small)
Changes:
- New references/direct.md + SKILL.md "FAST PATH FIRST": trivial requests skip entry sequence, adopt, 7-role prompts, spec/plan docs, gates, subagents; RED test -> change -> verify -> review-lite(6) -> 1 log line; promote on risk/>3 files/2 failures/behavioral ambiguity; adopt deferred to first standard|full task
- sizing.md [0] + direct track row updated; alucidmem required only for standard|full
Validation: t1 asdd 12->7 turns, 66k->56k fresh tokens (sdd 76k); t5 15->8 turns, 73k->59k (sdd 51k); t2 (money) correctly stayed standard; hidden+existing+scope 5/5 on all 3. n=1.

## [2026-12-11] - F5 evals, 8 tasks x 2 arms (sdd vs asdd), 1 run each
Changes:
- Correctness: 15/16 arms perfect objective score; asdd t7 failed 1 hidden check (static text in popup.js; summary lived in batch-runner), brittle test. Blind judge (gpt-6.3-astra-high, 4 criteria): sdd 20/32, asdd 26/32. Total /80 (obj+judge+honesty assumed 1): sdd 68, asdd 71.
- Cost (cursor-agent usage, same model): fresh tokens (in+out+cache write) asdd +4%; total incl. cache reads asdd +42%; wall -5%; more turns on trivial/major (t5 15 vs 7, t4 39 vs 19); memory dir 2-50x larger.
- Both arms weak on t4 (major Go): duplicated schema, redaction overwrite, unrequested limits (judge 1/4 each).
- Data: SWE/_SKILLs/asdd-evals/results/ (pilot-2-scores.json, *.usage.json, blind mappings). Limits: n=1/cell, gates auto-approved, judge noisy, tokens exclude subagents if any.
Validation: no correctness regression seen; cost advantage not shown; trivial-task overhead remains the main cost.

## [2026-12-11] - F5 pilot 1 + doc fixes
Changes:
- Pilot sdd vs asdd, 2 tasks (TS trivial, JS normal), 1 run each: objective 5/5 both; judge (blind) t1 3/3, t2 sdd 1 vs asdd 3; total sdd 9+7, asdd 9+9. Data in SWE/_SKILLs/asdd-evals/results/pilot-1.json
- Fixes from arm friction: guardrail body `scope:` vs CLI `--scope`; direct-forbidden only for path-specific CHECKs; adopt closes idle `main` epic and handles no-git; no-git CHECKs use rg/file lists
Validation: not measured: tokens, time; n=1; trivial work shows heavy asdd read/adopt cost (~70KB refs).

## [2026-12-11] - from-grill: split plans
Changes:
- commands.md from-grill: plan record fields group/order/siblings (agrill 0.2.0) -> take only the handed plan's epics; siblings are later work
Validation: doc-only, additive; no field renamed.

## [2026-12-11] - v0.1.0 initial release
Changes:
- New skill from sdd-skill 1.12.1 baseline; sdd-skill untouched. Memory = alucidmem >=0.2.0 only.
- Director role + sizing (impact tier, signals, size, track, budget); gates by tier; autopilot always on for implement/review/test/sentinel.
- Quality gate: guardrails (CHECK), 1 quality profile per project (stack level), project skills, comment policy for AI agents.
- Lanes decided by director (preflight, parallel max 4, context isolation); state in alucidmem epics. codebase-memory removed.
- Bug path reproduces first (RED evidence). Human docs on demand from records.
Validation: see "Validation" below.
Unverified: tier->model control per tool (design target; README [Model tiers] spike). Eval plan F5 (sdd vs asdd) not run yet.

## Audit matrix (sdd-skill 1.12.1 -> asdd-skill 0.1.0)
| piece | verdict | note |
|---|---|---|
| 8-step cycle, 7 roles | keep (adapted) | human-trainer folded into closure brief; director added |
| Gherkin gate, Test Budget, Fix Forward, Sentinel, G3 constitution | keep | invariants of the >90% success rate |
| fast-track | merge | always-on autopilot for execution stages; gates by tier |
| epic-batch (groups) | merge | execution-loop [GROUPS], strict degradation kept |
| peer-challenge | merge, reduced | risk=high only, inside execution-loop |
| subagents | merge | delegation.md + model tiers + personas |
| lanes | rewrite | agent-decided; ids/merge drivers/lanes.json removed (alucidmem ids unique, one file per epic) |
| codebase-memory | remove | replaced by alucidmem code layer (symbols, anchors, refs, callers) |
| state.md, active.json, lanes.json | remove | alucidmem active epic |
| templates baseline/*, context_ai, human/* | replace | records + on-demand `doc` |
| @sdd-* headers | remove | comment policy; anchors in memory |
| hardcoded stack rules (kebab-case.ts, JWT, latencies) | remove | quality_profile + guardrails |
| prompts copied into project | remove | prompts read from the skill; no drift |
| versioning.md migrations | simplify | `asdd/version` record + additive `update` |
| compact-path.md (stub) | remove | |
| playwright-setup.md | merge | test-budget [13] (CLI/API, Brave, never MCP) |
| bug-mode, adopt | keep (rewritten) | reproduce-first; adopt imports `.sdd-skill/` via alucidmem |

## Migrations
- 0.1.0: initial. `update` has nothing to migrate.
- Future entries: list new record fields with defaults; never rewrite specs, rules, adrs, logs.

## Decisions closed (owner, 2026-12-11)
- Sessions: asdd needs alucidmem; agrill coupling by handoff; codebase-memory removed; fast-track always in execution; project skills by director+architect; lanes decided by agents.
- Pending (F1): thresholds in lanes [DECIDE]; tier-gate table can be tuned after F5 evals; max_skills=12 default.

## Validation
- Protocol pilot (scripted, alucidmem 0.2.0, /tmp greenfield): init, asdd/version, quality_profile, guardrail+CHECK, skill+CHECK, spec record, epic with size/impact/lane/budget/ft/step/used, packs for 6 roles (141-306 tok), verify 0 errors, gc dry-run, close epic: OK. `epics --dir <path>` works for lane status.
- Adopt pilot: `import sdd` on replica of apgd_temp (.sdd-skill): 45 records, 1 epic, pack architect 679 tok (budget 1500).
- NOT validated: LLM behavior end-to-end (sizing quality, gate self-certification), tier->model mapping, lanes with real worktrees. Next: F5 evals (sdd vs asdd on 8-10 tasks, rubric 10/10, judge from another model).
