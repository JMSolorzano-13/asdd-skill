# sizing.md — @director step 0. Every `new`, `fix`, `from-grill`. Size by understanding+risk+recoverability, never by file count. AI-only.
Goal: smallest process that still proves the result. Small stays small; big gets full control. Cheap wins: bug of 3 lines inline beats full cycle.

[0 FAST PATH] trivial requests are caught BEFORE this file is read (SKILL.md FAST PATH FIRST, direct.md). Reaching sizing means the request is not plainly trivial, or a promotion happened.

[1 IMPACT — ask once, one line, user's language]
Ask: value of this work → `poc | mvp | client-small | client-large | prod | strategic` (+ optional caution `low|normal|high`).
Skip if: agrill handoff has `impact:` (confirm in same sizing line) | epic already has `impact`.
No answer→`client-small`, noted `impact=assumed`. Impact only raises rigor; lowering needs explicit user words.
tier: light={poc,mvp} | medium={client-small} | heavy={prod,client-large,strategic}. caution=high→tier+1 (max heavy).

[2 SIGNALS — director derives, asks only if unknown]
C comprehension: change + location known from memory/code? y|n (use `pack`, `code find`, `code callers`)
R risk surface (any→high): auth/authz | money | data mutation/migration | schema | public contract (API/DB/shared type) | security | prod infra | destructive op | new external integration. none→`none`.
D diff-resumable: another agent could resume from the diff + 1 line? y|n

[3 SIZE]
trivial = C=y & R=none & D=y        (copy, config, rename, localized bug with known cause, small refactor in covered code)
major   = (C=n & R≠none) | ≥2 of {new contract, migration, new module boundary, auth/security change} | new capability across modules
normal  = else (includes C=n & R=none: investigate first, promote if risk appears)
floors: R≠none→≥normal | tier heavy & R≠none→≥normal.
promotion mid-run (logged `DEC promote`): trivial→normal when R found|≥2 review rejects|scope grew; normal→major when contract/migration found. Never demote without user.

[4 TRACK]
| size | track | artifacts | cycle |
|---|---|---|---|
| trivial | direct | none by default (direct.md); epic+`spec/<id>` 5 lines only when `.alucidmem/` already holds an active epic flow | direct.md: RED→change→verify→review-lite→log line. no plan/tasks, no adopt, no subagents. |
| normal | standard | spec(lean)+plan+tasks | full autopilot loop |
| major | full | spec+plan+tasks+peer challenge+CERT | full loop + stricter gates |
direct forbidden when R≠none, or a path-specific guardrail CHECK touches the path (a guardrail with `scope: all` or tests-only does not count).

[5 RIGOR by impact tier] never lowered: guardrails, secrets, data safety, constitution gate G3, manual cert G6.
| | light | medium | heavy |
|---|---|---|---|
| G0 sizing confirm | auto | auto | human |
| G1 Gherkin | auto | human only if any US high-risk | human |
| G2 plan | auto | auto | human |
| G4 closure | auto | auto | human |
| G5 lanes | auto | auto if all pairs INDEPENDENT | human |
| Gherkin counts | min (happy+error/US) | by risk | by risk, high-risk 2/2/2 |
| docs | spec+tasks only | spec+plan+tasks | + ADR per decision + deep brief |
| CERT | only risk=high | only risk=high | any risk=high + main US happy path |
| peer challenge | risk=high | risk=high | risk=high |
| verifier≠writer | no | risk=high | risk=high |
G3 constitution gate and G6 manual certification are human in every tier. Auto gates run the self-certification bar in cycle.md and log `AUTO Gk`.

[6 BUDGET — per epic, set at open]
defaults: trivial `rounds=1 tok=30k` | normal `rounds=4 tok=150k` | major `rounds=8 tok=400k`. rounds=review rejections+test fails allowed before escalation.
agrill `budget_hint` (`rounds=N tok=Kk`, advisory): use if within 2× of default, else default + note.
tracking: after each reject|fail increment `used=r/N` in `--budget`. tokens: record only if tool exposes usage; else rounds+tasks only.
exhausted→STOP autopilot: `next=human:BLOCKED`, blocker `budget: <diagnosis 1 line>`. light: director may grant +50% once (log `DEC`); medium|heavy: ask user.
closure: log `budget used=<r>/<N> tok=<used|n/a>` in `log/<id>`.

[7 LANES DECISION] epics>1→lanes.md [DECIDE]. Else lane=none.
[8 OUTPUT to user, 1 line, user's language, no wait except heavy G0]
`SIZING epic=<id> size=<s> track=<t> impact=<i> gates=<auto|G1,G2..> budget=<b> lane=<l> — say "size X"|"impact Y" to change`
Then: `alucidmem handoff --epic <id> --role planner|implementer --size .. --impact .. --lane .. --budget .. --ft yes --inv "<inv>"`. direct→role=implementer; else role=planner.
[9 FROM GRILL] handoff record `epic/<slug>` gives impact,size_hint,budget_hint,priority,deps,touches,eval. use as inputs (size_hint advisory; signals decide). planner discovery asks only `open_questions`.
