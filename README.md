# asdd-skill — Adaptive Spec-Driven Development

> Status: beta (v0.2.0-beta.1). Evaluated on 8 real tasks against sdd-skill (no correctness regression seen, n=1 per task). Not yet validated: lanes with real worktrees, human gates G3 and G6, model tiers per tool. Report problems as issues.

asdd-skill turns an AI coding agent into a small development team. It plans, builds, reviews, tests and closes work. It sizes each task first, so small work stays small and big work gets full control. It stores all state in files, never in chat history.

It needs one tool: [alucidmem](https://github.com/JMSolorzano-13/alucidmem). alucidmem is the memory. It is a single Go binary. It keeps the live work state (active memory) and the long-term project knowledge (context memory).

asdd-skill is the successor of `sdd-skill`. It does not replace it. Both skills can live on the same machine. Old projects keep working.

Works in Claude Code, Cursor, OpenCode, Grok Build, Antigravity, and other agents that load Agent Skills.

---

## Contents

1. [What is new compared with sdd-skill](#1-what-is-new-compared-with-sdd-skill)
2. [Requirements and install](#2-requirements-and-install)
3. [Core ideas](#3-core-ideas)
4. [Command reference](#4-command-reference)
5. [Example A: new project](#5-example-a-new-project)
6. [Example B: adapt a project that already started](#6-example-b-adapt-a-project-that-already-started)
7. [Example C: daily work (direct, standard, full)](#7-example-c-daily-work)
8. [Example D: fix a bug](#8-example-d-fix-a-bug)
9. [Example E: several epics and lanes](#9-example-e-several-epics-and-lanes)
10. [Example F: start from an agrill-skill plan](#10-example-f-start-from-an-agrill-skill-plan)
11. [Example G: project skills](#11-example-g-project-skills)
12. [How "good code" is enforced](#12-how-good-code-is-enforced)
13. [Memory map: what is stored where](#13-memory-map-what-is-stored-where)
14. [Model tiers and subagents](#14-model-tiers-and-subagents)
15. [Team use with Git](#15-team-use-with-git)
16. [FAQ](#16-faq)
17. [Troubleshooting](#17-troubleshooting)
18. [Repository layout](#18-repository-layout)
19. [License](#19-license)

---

## 1. What is new compared with sdd-skill

| Topic | sdd-skill | asdd-skill |
|---|---|---|
| State | `.sdd-skill/` files (`state.md`, `active.json`, `lanes.json`) | `.alucidmem/` through alucidmem. No state files in the skill. |
| Task size | You choose the lane (`feature new`, `--fast-track`, `hotfix`, `bug`) | The `@director` asks for the impact once, measures risk, and picks the track: direct, standard or full. |
| Impact question | None | One line: poc, mvp, client-small, client-large, prod, strategic. It sets rigor and which gates need a human. |
| Execution | Fast-track is an option | Implement, review, test and sentinel always run on autopilot. A built-in gate checks that the code is good. |
| Good code | Rules fixed to one stack (TypeScript names, JWT, fixed latencies) | One quality profile per project at stack level, plus runnable guardrails, plus project skills. |
| Comments | `@sdd-*` header in every file | Comments are for AI agents. Default is none. Only short `~ why/inv/trap/ref` lines that memory does not already hold. |
| Project skills | None | `@architect` creates and keeps per-project recipes. `@director` approves. They remove duplicate code. |
| Lanes | Manual, never used | The `@director` decides inside sizing. Up to 4 epics. Context isolation is mandatory. |
| Code map | Optional external graph tool | Built into alucidmem: symbols, anchors, references, callers. |
| Budget | None | Each epic gets a round budget and an advisory token budget. |
| Bugs | Bug mode | Same, plus reproduce first: no fix without a failing test. |
| Human docs | `human/` folder generated per spec | A short closure brief. `DEV_LOG.md`, `TECH_STACK.md`, `ARCHITECTURE_ADR.md` render on demand from records. |
| Roles | 7 (planner, architect, implementer, review, tester, sentinel, human-trainer) | 7 (director, planner, architect, implementer, review, tester, sentinel). The human-trainer duty moved into the closure brief. |

What does not change: Gherkin scenarios are written and proven by tests. Test Budget stays. Fix Forward stays (never revert). Sentinel stays. The constitution gate stays human. Files are the only memory.

---

## 2. Requirements and install

### 2.1 Install alucidmem (required, version 0.2.0 or newer)

```bash
git clone https://github.com/JMSolorzano-13/alucidmem.git
cd alucidmem
make build                      # needs Go; builds ./bin/alucidmem
cp bin/alucidmem ~/.local/bin/  # any folder on your PATH
alucidmem version               # must print 0.2.0 or newer
```

Other options (go install, prebuilt binaries) are in the alucidmem README.

Optional but recommended: connect your agent to the alucidmem MCP server. The CLI always works without it.

```bash
alucidmem setup claude-code            # prints the config; add --apply to write it
alucidmem setup cursor
alucidmem setup instructions           # prints the agent protocol text
```

### 2.2 Install asdd-skill

```bash
npx skills add JMSolorzano-13/asdd-skill -g -y
```

Manual install (symlink), for example for Claude Code and Cursor:

```bash
git clone https://github.com/JMSolorzano-13/asdd-skill.git ~/SWE/_SKILLs/asdd-skill
ln -s ~/SWE/_SKILLs/asdd-skill ~/.claude/skills/asdd-skill
ln -s ~/SWE/_SKILLs/asdd-skill ~/.cursor/skills/asdd-skill
```

### 2.3 Optional: subagent personas for model tiers

```bash
cp references/agents/asdd-worker.md   ~/.claude/agents/
cp references/agents/asdd-verifier.md ~/.claude/agents/
# Cursor: copy to ~/.cursor/agents/ instead
```

See [Model tiers and subagents](#14-model-tiers-and-subagents).

### 2.4 Check

In your project, say to the agent: `/asdd-skill status`. If alucidmem is missing, the skill stops and prints the install steps.

---

## 3. Core ideas

### 3.1 Two memories, one tool

| Memory | What it is | Where |
|---|---|---|
| Active memory ("RAM") | What is being worked on now: role, task, step, next, blockers, decisions, files. One file per epic. Max 4 epics. 800 tokens each. | `.alucidmem/active/<epic>.md` |
| Context memory ("disk") | What the project is: rules, guardrails, ADRs, architecture, stack, quality profile, skills, feature map, function rules, logs, glossary. | `.alucidmem/context/<type>/<id>.md` |

An agent starts every session and every role with one command: `alucidmem pack --role <role> --epic <id> --query "<task words>"`. This loads only what that role needs, inside a token budget.

### 3.2 Sizing: the first thing that happens

For every `new`, `fix` and `from-grill`, the `@director` does this:

1. Asks one question: what is the value of this work? `poc`, `mvp`, `client-small`, `client-large`, `prod`, `strategic`. Optional: your caution (`low`, `normal`, `high`).
2. Measures three signals from memory and code: comprehension (do I know what to change and where?), risk surface (auth, money, data, schema, contract, security, prod, destructive operation), and diff-resumable (could another agent resume from the diff and one line?).
3. Picks the size and the track.

| Size | Track | What you get |
|---|---|---|
| trivial | direct | The fast path (see below). No spec files, no adopt, no subagents. Failing test first, change, verify, self-review, one log line. |
| normal | standard | Lean spec, compact plan, tasks, full autopilot loop. |
| major | full | Full spec, plan, tasks, peer challenge on high-risk tasks, certification test, stricter gates. |

Size is never decided by file count. Risk surface always lifts the size to at least normal. A task can be promoted during the work. It is never lowered without your words.

#### The fast path for trivial work

Small work stays small. Before the skill reads its long references, it checks whether the request is plainly trivial: the change and its place are named, no risk surface is involved, three files at most, and no active epic touches the same files. If yes, it reads only `references/direct.md` and works inline.

- It does not ask the impact. It assumes `client-small` and says so in one line. You can answer "size X" or "impact Y" to change it.
- It does not run `init --adopt`, does not write spec, plan or tasks, and does not spawn subagents.
- It writes a failing test first when the project has a test runner, makes the smallest change, runs the new tests and the tests of the touched code, and checks its own diff against six items. Guardrails in memory still apply.
- If `.alucidmem/` exists, it saves one `log` record. If not, it writes nothing besides code and tests. The adopt step is deferred to the first standard or full task.
- It promotes itself to standard when a risk signal appears, when more than 3 files or more than one area are involved, after two failed verifications, or when an ambiguity changes the behavior. Budget: about 10 turns and 30k fresh tokens.

In the pilot measurements (same model, same tasks), the fast path cut a trivial task from 12 to 7 turns and from 66k to 56k fresh tokens. A second trivial task went from 15 to 8 turns.

### 3.3 Gates by impact tier

| Gate | light (poc, mvp) | medium (client-small) | heavy (prod, client-large, strategic) |
|---|---|---|---|
| G0 sizing confirm | auto | auto | you |
| G1 Gherkin scenarios | auto | you, only if a story is high-risk | you |
| G2 plan | auto | auto | you |
| G3 constitution changes | you | you | you |
| G4 closure brief | auto | auto | you |
| G5 lanes | auto | auto if all pairs independent | you |
| G6 manual certification | you | you | you |

"Auto" means the agent checks a written bar and logs the evidence (`AUTO G1 ...`). It is never silent. A POC can lower docs and test volume. It never lowers guardrails, secret protection, data safety, G3 or G6.

### 3.4 The loop

```mermaid
flowchart LR
  D[director: sizing] --> P[planner: spec]
  P -->|G1| A[architect: plan and tasks]
  A -->|G2| I[implementer]
  I --> R[review: automatic gate]
  R -->|rejected| I
  R -->|approved| T[tester]
  T -->|fail 1| I
  T -->|fail 2| S[sentinel: one pivot]
  S --> A
  T -->|pass, more tasks| I
  T -->|pass, all done| C[closure: G3, G4, verify, merge]
```

The part from implementer to sentinel is autopilot. It never waits for you. It stops only for: a blocked epic, the constitution gate (G3), manual certification (G6), or an exhausted budget.

### 3.5 Budget

Each epic gets a budget when it opens: `rounds` (review rejections plus test failures allowed) and an advisory `tok`. Defaults: trivial `rounds=1 tok=30k`, normal `rounds=4 tok=150k`, major `rounds=8 tok=400k`. When rounds run out, the loop stops and the director decides (light tier, one +50% grant) or asks you.

---

## 4. Command reference

All commands start with `/asdd-skill`.

| Command | What it does |
|---|---|
| `init --new` | Greenfield foundation: stack, quality profile, guardrails, constitution proposal, architecture. |
| `init --adopt [--from-sdd]` | Adapt an existing project. Imports `.sdd-skill/` if it exists. Writes only `.alucidmem/`. |
| `new "<what>" [--epics a,b]` | Size the work and start it. With several epics, the director decides lanes. |
| `fix "<symptom>"` | Bug path. Reproduce first. Regression test required. |
| `from-grill <plan> [<epic>..]` | Start from an agrill-skill handoff. |
| `continue` | Resume from alucidmem state. Also re-shows a pending gate. |
| `status` | Epics, steps, gates waiting, blockers, health. |
| `amend <epic> "<change>"` | Change the spec of an open epic. |
| `guardrail add "<rule>"` | Add a hard limit. The architect adds a runnable check. |
| `skill list`, `skill propose "<recipe>"`, `skill retire <name>` | Manage project skills. |
| `doc <kind>` | Render human documents from records. Kinds: `dev-log`, `stack`, `adr`, `spec <id>`. On demand only. |
| `verify`, `gc [--apply]` | Memory health and safe cleanup. |
| `lanes status`, `lanes abort <id>` | Emergency lane control. |
| `update` | Migrate project records to a newer skill version. |

You can also say "continue", "what's next" or "resume".

---

## 5. Example A: new project

Goal: a small inventory API for a workshop. Nothing exists yet.

```text
You:    /asdd-skill init --new
Agent:  alucidmem 0.2.0 found. Created .alucidmem/ for project "taller-inventario".
        [director] Impacto del proyecto: poc | mvp | cliente-pequeño | cliente-grande | prod | estratégico ?
You:    mvp
Agent:  [planner] 4 preguntas:
        1) Problema y usuarios?  2) Flujo principal y casos borde?
        3) Stack preferido?      4) Hay producción hoy?
You:    Inventario de refacciones, 3 usuarios del taller, API REST. Python. Aún sin producción.
Agent:  [architect] Foundation:
        stack/main        python 3.12, fastapi 0.115, sqlite (versions checked with uv)
        quality/stack     preset python + generic, edited to your tools (ruff, pytest)
        gr/* (9)          no-secrets, sql-parameterized, authz-on-protected, no-destructive-ddl ...
        arch/overview     api / services / repositories
        constitution      3 rules proposed. G3: apruebas? (approve / change)
You:    approve
Agent:  alucidmem verify: 0 errors. Next: /asdd-skill new "<first feature>"
```

Result in your repo:

```text
.alucidmem/
  active/            (empty until the first epic)
  context/
    stack/ quality_profile/ guardrail/ rule/ architecture/ reference/   (one Markdown file per record)
```

Then start the first feature:

```text
You:    /asdd-skill new "alta de refacciones con stock mínimo"
Agent:  SIZING epic=001-refacciones size=normal track=standard impact=mvp gates=auto
        budget=rounds4/150k lane=none — say "size X" or "impact Y" to change
        [planner] 2 preguntas: ...
```

The planner writes `spec/001-refacciones` with Gherkin scenarios and a `Verify:` section (how to check the result in 5 minutes). The architect writes the plan and tasks. Because the tier is light, G1 and G2 pass automatically and are logged. The loop runs to the end. You get a closure brief:

```text
Epic 001-refacciones — closed 2026-12-12
Done: Added part registration and minimum stock alert. 6 tests pass.
Decided alone: G1, G2 self-approved (AUTO). Chose SQLite for the MVP (adr/001).
Check in 5 minutes: curl -X POST localhost:8000/parts -d '{"sku":"A1","stock":2,"min":5}' → 201 and alert=true
Open: TD-001 no pagination on GET /parts.
Budget: rounds 1/4 | tests 6 | merge 4f2a9c1
```

---

## 6. Example B: adapt a project that already started

Two cases. Both write only inside `.alucidmem/`. Your code stays untouched.

### B1. The project uses sdd-skill (`.sdd-skill/` exists)

```text
You:    /asdd-skill init --adopt --from-sdd
Agent:  alucidmem init ... ok
        alucidmem import sdd .sdd-skill   (dry run)
        plan: 41 records (rule 18, adr 9, stack 1, architecture 1, log 6, feature 5, reference 1) + 1 epic from state.md
              redactions: 0
        Aplico el import? (ok / cancel)
You:    ok
Agent:  imported. Gaps that asdd needs and sdd never had:
        quality/stack   inferred from your constitution + code (python, ts-react). Review it.
        gr/*            9 seed guardrails + 2 found in your constitution ("never edit master_conn core")
        map/*           feature map for 5 modules (anchored to code)
        Reglas importadas: 18. Las 5 más vinculantes:
          constitution/iii-python-code  ... (shown)
        Están bien? (ok / fix)
You:    ok
Agent:  alucidmem verify: 0 errors, 2 warnings (anchor_drift on 2 records; touched).
        .sdd-skill/ stays as a read-only archive. Delete it only when you decide.
```

Typical effect: loading the project context for an agent drops by about 88-90% in tokens. Measured on replicas of real projects (see the alucidmem README).

Rules while both exist:

- Do not run sdd-skill and asdd-skill on the same epic at the same time.
- Open specs in sdd-skill can finish there. New work goes through asdd-skill.

### B2. The project has code but no skill structure

```text
You:    /asdd-skill init --adopt
Agent:  alucidmem init ... ok. code index: 214 files, languages: python (probable), typescript (probable)
        [architect] Scanned manifests, README, CI. 7 preguntas (agrupadas):
        1) Qué hace y para quién?  2) Qué está terminado y qué falta?  3) Dónde se despliega? (hay prod?)
        4) Mayor deuda técnica?    5) Qué archivos NO se tocan?          6) Impacto del proyecto?
You:    ...answers...
Agent:  Created (all marked source=inferred until you confirm):
        stack/main, arch/overview + 5 arch/<module>, quality/stack (dominant style; 3 deviations listed as debt),
        gr/* (read-only-core: master_conn.py), fn/* for 8 critical functions (anchored),
        debt/register: 11 items, map/*: 5 modules.
        Constitution proposal: 6 rules. G3: apruebas?
```

There is no forced "stabilization epic". Old code follows the new rules when you touch it, inside the task `Files:`. Deviations stay in the debt register.

### B3. Roll back

Delete `.alucidmem/` (or revert the adopt commit). The project code was never changed.

---

## 7. Example C: daily work

### C1. Direct track (trivial)

```text
You:    /asdd-skill new "el botón Guardar dice 'Guarar'"
Agent:  size=trivial track=direct impact=assumed client-small — say "size X" to change
        [direct] test first: label test fails ✓. fixed web/src/Form.tsx:42. tests ✓. review-lite ✓. log saved.
        Closed. Check: open /form → button reads "Guardar".
```

Direct is blocked when the change touches auth, money, data, schema, contracts, security or a path guarded by a specific guardrail. The skill promotes it to standard instead.

### C2. Standard track (normal)

Ask for the feature. The director sizes. The planner writes the spec. The architect writes plan and tasks. The loop runs. At G4 you read a 10-line brief.

### C3. Full track (major, heavy impact)

```text
You:    /asdd-skill new "cobro con tarjeta (Stripe)"
Agent:  Impacto? You: prod
Agent:  SIZING epic=021-cobro size=major track=full impact=prod gates=G0,G1,G2,G4,G5 budget=rounds8/400k
        ¿Confirmas el dimensionamiento? (ok / size X / impact Y)
You:    ok
...     planner: spec with 2/2/2 scenarios for each high-risk story → you approve G1
...     architect: plan + ADR for the idempotency design + Challenge→impl questions → you approve G2
...     autopilot: implement → review (different model tier if configured) → test; certification test once
...     G3: 1 rule added (never log card data) → you confirm
...     G4: brief → you answer "entendido"
```

---

## 8. Example D: fix a bug

```text
You:    /asdd-skill fix "al borrar una refacción con movimientos devuelve 500"
Agent:  SIZING size=normal (touches data) track=standard impact=client-small
        [planner] Reproduzco primero.
        repro: tests/test_parts.py::test_delete_part_with_movements → FAIL (IntegrityError) ✓ reproduced
        hypotheses: 1) FK sin ON DELETE (evidence: schema)  2) servicio ignora la excepción (evidence: services/parts.py:88)
        root cause confirmed: FK without cascade policy and unhandled IntegrityError.
        [implementer] fix + regression test (RED before, GREEN after).
        [tester] RED on parent commit ✓, GREEN now ✓, risk surface (movements list) ✓.
        signature saved in debug/signatures.
```

If the bug cannot be reproduced after three attempts, the agent asks you for data. If it still fails, the epic is marked `unreproduced`. The agent never says "fixed". Closure needs your manual certification (G6).

---

## 9. Example E: several epics and lanes

You do not manage lanes. You ask for several epics. The director decides.

```text
You:    /asdd-skill new --epics "reporte mensual" "alta de proveedores" "login con roles"
Agent:  SIZING 3 epics: 031 normal, 032 normal, 033 major. impact=client-small
        PREFLIGHT:
          031|032: INDEPENDENT (files disjoint, no shared surface)
          031|033: SERIALIZE (both touch auth middleware)
          032|033: INDEPENDENT
        LANES batch=b1 waves=W1[032,033] W2[031] mode=parallel isolation=subagent merge=032,033,031
        G5: auto (all W1 pairs independent, tier medium)
```

What happens next:

- Lane 032 and lane 033 each run in their own subagent and git worktree. Each starts with `alucidmem pack --epic <id>` and shares no chat.
- Each lane has its own active epic file. The 4-epic cap of alucidmem is the lane cap.
- A lane never edits existing project records (rules, guardrails, skills, stack). It writes `PROPOSE ...` lines. The coordinator applies them after the merge.
- The coordinator merges one lane at a time. It runs the test suite on the merged result. Then wave 2 starts.

If the tool has no subagents, the director falls back to sequential execution with a context restart between epics.

Check the state any time: `/asdd-skill lanes status`.

---

## 10. Example F: start from an agrill-skill plan

agrill-skill plans the epics. asdd-skill builds them. The link is a structured handoff stored as records.

```text
You (in agrill):  /agrill-skill handoff taller-inventario
Agent:            wrote feature epic/taller-inventario-001-refacciones ... (3 epics, 12 glossary terms, 4 ADRs)

You (in asdd):    /asdd-skill from-grill taller-inventario
Agent:            3 epics found. Order by deps: 001 -> 002 -> 003.
                  SIZING uses impact, size_hint, budget_hint, touches, deps and eval from the plan.
                  Only open questions from the plan are asked again.
```

If alucidmem was not available while planning, agrill writes `.grill/plans/<slug>/handoff.md`. `from-grill` replays it with `alucidmem save`. The result is the same.

---

## 11. Example G: project skills

A project skill is a recipe for something you do often in this project. The architect writes it. The director approves it. It cannot be saved without a runnable `CHECK:` and a code example (anchor).

```text
You:    /asdd-skill skill propose "crear endpoint REST"
Agent:  [architect] No similar skill found (search + near-duplicate report).
        Draft skill/rest-endpoint, anchored to api/orders.py#create_order:
          when: new REST endpoint
          do:   1.copy create_order shape 2.thin handler 3.logic in services/ ...
          reuse: errors.to_http, auth.require_user
          CHECK: pytest tests/api/test_<name>.py -q && rg -n "require_user" api/<name>.py
        CHECK ran on the example: pass.
        [director] approved (3 of 12 slots used).
```

From now on, `pack` gives the skill to the architect (tasks cite it), the implementer (follows it) and the reviewer (checks the CHECK). Result: the same problem is solved the same way, with no copy-paste.

At each closure the architect reviews skills: stale anchor, contradiction with a new rule, unused for 5 closures (retire proposal).

---

## 12. How "good code" is enforced

Four authorities, all in memory, all loaded by `pack`:

| Authority | Record type | Rule |
|---|---|---|
| Guardrails | `guardrail` | Hard limits with a runnable `CHECK:`. Max 40. Never waived by any tier. |
| Quality profile | `quality_profile` | One per project. Stack level. Sections per component (python, go, ts-react ...). Starting points in `references/quality-presets.md`. |
| Constitution | `rule` | Project law. Changes need your approval (G3). |
| Local patterns | `function_rule`, `skill` | How this project does X. Anchored to code. |

Before submit, the implementer checks reuse with `alucidmem code find`, applies skills, and runs formatter, linter and guardrail checks. The review (automatic, inside the loop) runs the checks again and rejects on: guardrail failure, secrets, injection, missing authorization, risk=high without tests, comment-policy violation, duplicate of an existing symbol. A rejection triggers Fix Forward, not a pause.

Comments are for AI agents. Default is no comment. Allowed forms are one line: `~ why: ...`, `~ inv: ...`, `~ trap: ...`, `~ ref: <record>`. A comment must be non-obvious, absent from memory, and not repeated. `@sdd-*` headers are not generated. Measure with `alucidmem code comments <paths>`.

---

## 13. Memory map: what is stored where

| Need | Record type | Topic pattern | Owner |
|---|---|---|---|
| Spec, plan, tasks | `feature` | `spec/<id>`, `plan/<id>`, `tasks/<id>` | planner, architect |
| Feature map | `feature` | `map/<area>` | architect |
| Lane batch | `feature` | `lanes/<batch>` | director |
| Decisions | `adr` | `adr/NNN-slug`, `adr/pivot-<id>-t<N>` | architect, sentinel |
| Constitution | `rule` | `constitution/<section>` | architect (after G3) |
| Guardrails | `guardrail` | `gr/<slug>` | architect |
| Quality profile | `quality_profile` | `quality/stack` | architect |
| Stack | `stack` | `stack/main` | architect |
| Project skills | `skill` | `skill/<name>` | architect |
| Function contracts | `function_rule` | `fn/<module>.<name>` | architect |
| Logs, debt, signatures | `log` | `log/<id>`, `debt/register`, `debug/signatures` | planner |
| Glossary | `glossary` | `term/<x>` | planner |
| Skill version | `reference` | `asdd/version` | director |

Full rules: `references/alucidmem-protocol.md`.

---

## 14. Model tiers and subagents

The skill never names a model. It names three tiers:

| Tier | Used for |
|---|---|
| director | Sizing, planner, architect, sentinel, lane coordination |
| worker | Bounded implementation, test runs, exploration |
| verifier | Review and certification at risk=high. A different model from the one that wrote the code. |

Each tool maps a tier to a model in its own way. The two persona files in `references/agents/` carry `model: inherit` by default. Edit that line to a cheaper or stronger model if your tool supports it.

Status: the mapping is a design target. Behavior is safe without it. If a tool cannot set a model, the subagent inherits the parent model and the skill writes one log line. Correctness never depends on the mapping.

Spike to verify one tool (about 10 minutes):

1. Copy the personas to the tool's agents folder and set a different `model:` in each.
2. Ask the agent to spawn `asdd-worker` with the prompt "Report your model name and nothing else".
3. If the reported model matches, mark that tool as verified in your project (`reference ref/model-tiers`).

Subagents are used only for: exploration, parallel writers on disjoint files, lane isolation, an independent verifier at high risk. Small tasks never go to a subagent.

---

## 15. Team use with Git

- Commit `.alucidmem/`. It has its own `.gitignore` for the cache (`index/`).
- Each record and each epic is one file. Two people on different records or epics merge without conflict.
- Same record edited on two branches: normal Git conflict on that one file. Fix it, then run `alucidmem verify`.
- Review `.alucidmem/` diffs in pull requests like code.
- After `git pull`, nothing special is needed. If search looks wrong, run `alucidmem rebuild`.

---

## 16. FAQ

**Does asdd-skill work without alucidmem?** No. It stops and prints install steps. Memory is part of the design.

**Does it work without agrill-skill?** Yes. agrill-skill is an optional planner in front.

**Can I keep using sdd-skill?** Yes. They coexist. Do not run both on the same epic.

**Is the old code-graph tool required?** No. asdd-skill does not use it. alucidmem has its own symbol index, references and callers.

**Will a POC skip security?** No. Guardrails, secret protection, G3 and G6 do not depend on the tier.

**Who writes the project docs?** Nobody, by default. Run `doc` when you want `DEV_LOG.md`, `TECH_STACK.md` or `ARCHITECTURE_ADR.md`. They are views of the records.

**What if the agent loses context?** It runs `alucidmem pack --role <role> --epic <id>` and reloads its role prompt. The epic file keeps an invariants line.

**What language does it use?** Skills, records and code are in English. The agent talks to you in your language.

---

## 17. Troubleshooting

| Symptom | Fix |
|---|---|
| "alucidmem not found" | Install it (section 2.1). Check `which alucidmem`. |
| `alucidmem version` older than 0.2.0 | Rebuild from the repository. |
| Pack output ends with `dropped=N` | Raise `--budget` or add `--query` words. |
| `STALE` or `anchor_drift` records | Check the record against the code. Then `alucidmem touch <id>` or supersede it. |
| `verify` reports `skill_missing_check` | A skill or guardrail has no `CHECK:` line. Add one with `save` (same topic). The skill never saves one without it. |
| Epic cap reached (4) | Close one: finish it or `handoff --status archived`. |
| Search results look wrong after a pull | `alucidmem rebuild`. |
| Gate is waiting | `/asdd-skill continue` shows it again. |
| Budget exhausted | Read the blocker line. Say "continue" to grant more (light), or decide. |

---

## 18. Repository layout

```text
SKILL.md                        entry point and router
README.md                       this file
DEV_LOG.md                      change log, audit matrix, migrations
TECH_STACK.md                   requirements and commands
ARCHITECTURE_ADR.md             decisions
references/
  alucidmem-protocol.md         memory contract: commands, topics, epic fields
  sizing.md                     impact, signals, size, track, gates, budget
  cycle.md                      flow, gates, closure
  execution-loop.md             autopilot, groups, fix forward, git
  quality-gate.md               guardrails, quality profile, review checklist, comments
  project-skills.md             per-project skills
  lanes.md                      lane decision, preflight, merge
  delegation.md                 subagents and model tiers
  test-budget.md  bug-mode.md  adopt.md  init-new.md  commands.md
  quality-presets.md  guardrails-seed.md
  prompts/                      director, planner, architect, implementer, review, tester, sentinel
  templates/                    record bodies
  agents/                       subagent personas
```

Related projects: [alucidmem](https://github.com/JMSolorzano-13/alucidmem) (memory), [agrill-skill](https://github.com/JMSolorzano-13/agrill-skill) (planning interview).

---

## 19. License

MIT. See `LICENSE`.
