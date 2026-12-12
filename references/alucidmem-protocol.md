# alucidmem-protocol.md — only memory. AI-only.
asdd=stateless skill; project state=`.alucidmem/` (git-tracked). No state.md, no active.json, no lanes.json. Chat history irrelevant. Requires alucidmem>=0.2.0.

[ACCESS] MCP tools if listed in session (`mem_*`,`code_*`; profile `full` needed for `mem_verify`) else CLI via shell (always complete). Same semantics. CLI forms below.
| need | CLI | MCP |
|---|---|---|
| context bundle | `alucidmem pack --role R --epic E --query Q [--budget N]` | mem_pack |
| search | `alucidmem search WORDS.. [--type T]` | mem_search |
| read one | `alucidmem get KEY` | mem_get |
| save/update | `alucidmem save --type T --topic K --owner R [--scope S] [--anchor path#Sym] [--supersedes ID] [--body X]` (body via stdin ok) | mem_save |
| epic state | `alucidmem handoff --epic E [--status] [--role] [--task] [--step] [--next] [--spec] [--size] [--impact] [--lane] [--budget] [--ft] [--inv] [--decision D].. [--blocker B].. [--file F]..` | mem_handoff |
| re-verify | `alucidmem touch KEY` | — |
| symbols | `alucidmem code index|outline PATH|find PAT|refs NAME|callers NAME` | code_find, code_outline, code_refs, code_callers |
| comments | `alucidmem code comments [PATH..]` | — |
| health | `alucidmem verify` ; `alucidmem gc [--apply]` | mem_verify |
| status | `alucidmem status` ; `alucidmem epics` ; `alucidmem timeline` | mem_status |
| docs | `alucidmem export --to md` | — |

[RULES]
1 session start|after compaction|role switch in new session→`pack --role R --epic E --query <task words>`. never re-read old chat.
2 every role switch→`handoff` (role,task,step,next + decisions/files). Only passed fields change. decisions append (≤10, oldest pruned) → durable knowledge goes to `save`, not decisions.
3 durable knowledge→`save` (same topic overwrites body AND owner: `get` first; owned by another role→save new topic with `--supersedes`); same `--type --topic --scope` updates in place. owner=role name. one fact per record. no secrets, raw logs, chat.
4 before any code change→`code find`/`code outline`; honor `STALE`, `anchor_state`. Coverage line absent→never claim a symbol does not exist.
5 `END used= budget= dropped=` dropped>0→raise `--budget` or add `--query`; never assume completeness.
6 anchors: `--anchor path#Symbol` binds record to code; drift→re-check code vs record, then `touch` or supersede.
7 never edit `.alucidmem/` files by hand; never commit `.alucidmem/index/`.
8 secrets: save blocked by scanner; if blocked, rewrite without secret, never `--redact` to force.

[EPIC STATE] file `active/<id>.md`. cap 4 active, 800 tok each. id=`NNN-slug` (a-z0-9_-, ≤41).
fields: status(active|done|archived) role task step next spec session updated inv size impact lane budget ft.
- role∈director|planner|architect|implementer|review|tester|sentinel
- step=`T<n>/<N> G<k> f<0-2> a<attempts>` (task n of N, group k, fails, attempts). direct track: `T1/1`.
- next=role | `human:G1|G2|G3|G4|G5|G6|SIZING|BLOCKED`
- spec=id. size=trivial|normal|major. impact=poc|mvp|prod|client-small|client-large|strategic. lane=none|seq|parallel. budget=`rounds=N tok=Kk` (+`used=r/N`). ft=yes (always in execution).
- inv (set once at open, `--force-inv` forbidden):
`inv: gates per matrix, G3+G6 never auto | Fix Forward never revert | guardrails=law, CHECK must run | verify by running, never claim | memory only via alucidmem | context lost->mem_pack`
- blockers ≤5 (BLOCKED reasons). files ≤20 (touched). decisions ≤10 (dated; prefix `AUTO Gk` for self-certified gates, `RULE+ <text>` for constitution proposals, `DEC` normal, `TD+` new debt, `PROPOSE <type>/<topic>` lane-deferred project record).

[TOPICS] one namespace, no collisions.
| type | topic | owner | note |
|---|---|---|---|
| feature | `spec/<id>` `plan/<id>` `tasks/<id>` `bug/<id>` `map/<area>` `lanes/<batch>` `epic/<slug>`(agrill) `plan/<plan>`(agrill) | planner,architect,director | scope `epic:<id>` while open else project |
| architecture | `arch/overview` `arch/<module>` | architect | |
| adr | `adr/NNN-slug` `adr/pivot-<id>-t<N>` `grill/<slug>`(agrill) | architect,sentinel | ids sequential: `alucidmem search adr/` max+1 |
| rule | `constitution/<section>` | architect | only after G3 confirm |
| guardrail | `gr/<slug>` | architect | needs `CHECK:`; ≤40 |
| quality_profile | `quality/stack` | architect | exactly 1 active |
| stack | `stack/main` | architect | exact versions |
| skill | `skill/<name>` | architect | needs `CHECK:`; ≤12; director approves |
| function_rule | `fn/<module>.<name>` | architect,implementer | anchored |
| log | `log/<id>` `debt/register` `debug/signatures` `decisions/<id>` | planner | compacts at 200 lines |
| reference | `asdd/version` `ref/<name>` | director | |
| glossary | `term/<x>` | planner | |
[VERSION] `asdd/version` reference: `skill_v=<semver> alucidmem_min=0.2.0 opened=<date>`. Written at init. Passive check: skill_version > skill_v→1 line "asdd v[Y] available; run /asdd-skill update". `update`: re-read CHANGELOG-style notes in DEV_LOG.md of skill, apply additive migrations only (new fields default), `alucidmem migrate`, rewrite `asdd/version`. Never rewrites specs/rules/adr/log.

[IDS] epic/spec id `NNN-slug`: NNN = 1 + max of the first digit run in ids of `alucidmem epics`, topics `spec/*` (also imported sdd ids: `spec-010-m3p-x`→10, `bug-002-..`→2) and git branches `spec/*`. Allocated by director only (before any branch/worktree exists).
[PACK ROLES] director→`planner` pack | planner | architect | implementer | review | tester | sentinel. `skill` records reach planner,architect,implementer,review,tester via pack.
[GIT] `.alucidmem/` committed (own .gitignore). Two lanes edit same record→normal git conflict on that file; fix then `verify`. Lane rule: lanes.md.
