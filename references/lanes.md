# lanes.md — lanes = up to 4 epics concurrent in one execution. DECIDED BY @director inside sizing; human does not type lane commands. AI-only.
sdd lanes were manual (plan/start/merge by hand)→unused. asdd: agents decide, same proven mechanics (preflight, rehearsal, ordered merge), state in alucidmem. One page: when+how.

[DECIDE — director, at sizing, only when epics>1] first match wins:
1 epics=1→`lane=none`.
2 run P5 PREFLIGHT (below)→pair verdicts.
3 all pairs DEP|SERIALIZE (or no INDEPENDENT pair)→`lane=seq`: sequential chain, ordered by deps, context restart between epics (`pack`), session cap 2.
4 ≥1 INDEPENDENT pair→`lane=parallel` for those epics, ≤4 concurrent, iff ALL: (a) context isolation available (subagent per epic, or separate sessions) (b) budget check: sum(epic budgets)×1.25 ≤ what the user allowed / no user speed preference conflict; else `seq` (c) git repo clean on base (d) alucidmem active-epic cap not exceeded (≤4).
   dependent epics wait in `lanes/<batch>` waves; next wave starts after merges.
5 no isolation available→degrade to `seq` (log `DEC lanes degraded: no isolation`).
G5 by tier (sizing.md): light auto | medium auto if all pairs INDEPENDENT | heavy human `approve lanes`/`change`. Never skipped for heavy.
Output 1 line: `LANES batch=<id> waves=W1[a,b] W2[c] mode=parallel|seq isolation=<subagent|session|restart> merge=<order>`.

[P5 PREFLIGHT — deterministic, no code written] per epic from plan+tasks (or agrill `touches`/`deps` before plans exist): F=∪task `Files:`, S=shared surfaces (migrations, lockfiles, shared config, barrel/index, shared schema|types, project-scope records to be updated), out=contracts defined, in=contracts consumed, rt=runtime shared (db|port|fixtures).
pair verdict: F∩F≠∅ (same path|dir prefix) or S∩S≠∅→SERIALIZE | in(B)∩out(A) or B's US needs A's behavior→DEP A→B | rt shared & not parametrizable (port offset, db suffix)→SERIALIZE | else INDEPENDENT.
waves: level=1+max(level of predecessors); SERIALIZE pair→lower NNN first; wave ≤4. single shared-conflict task→offer prerequisite T0 on base before branching.
Before plans exist (planning phase): use `touches` coarsely; re-run P5 at G2 of each epic with real `Files:`; if verdict worsens→re-plan waves (director).
Record: `save feature lanes/<batch>` body: `base= waves= pairs=<a|b:verdict,why> merge-order= rt-offsets= status=`.

[START — coordinator=director session; base branch checked out, clean]
per epic of next wave (deps merged): allocate id NNN (director only); open its epic on base (`handoff --epic <id> --lane parallel ...`) and commit `chore(asdd): open lane <id>` on base BEFORE branching, so the lane branch carries its epic file. Then `git worktree add -b spec/<id>-<slug> ../<repo>-lanes/<id> <base>`. Parallel lanes always get a worktree (concurrent writers must not share a working tree). After this the coordinator never edits a running lane's epic file (avoids merge conflicts on it).
Isolation: each lane = subagent (or separate session) started inside its worktree, bound with `--epic <id>`: first `pack role=<role> epic=<id>`; no shared chat. Coordinator reads lane state with `alucidmem epics --dir <worktree>`; never the lane's chat.
runtime env per lane: `ASDD_PORT_OFFSET=<100*i> ASDD_DB_SUFFIX=_<id>` honored by tests/dev servers. untracked setup needs (.env, deps install)→listed to user, never auto-run, never read secrets.
After start: lane epics run their own loop (execution-loop.md) inside their worktree/context.

[LANE RULES]
- commit only own branch; never checkout|merge|push base; never `git worktree`.
- write only: tasks' `Files:` ∪ own epic file ∪ NEW records. Other file needed→if ∈ another lane's F: BLOCKED (`blocker: footprint <file>`) else proceed + decision `DEC footprint-breach <file>` (review flags).
- project-scope records (rule, guardrail, skill, quality_profile, stack, existing adr/architecture): lane does NOT edit existing ones. Needs change→decision `PROPOSE <type>/<topic> <change>`; coordinator applies after merge. New records (new topic keys, `epic:<id>` scope) allowed freely (no collisions: ids unique).
- review: diff ⊆ Files∪allowed else `footprint-breach`.
- rehearsal at each handoff to review: `git merge-tree --write-tree --name-only HEAD <base>`; exit≠0→blocker `drift-conflict <files>`, run SYNC now; clean→sync at closure.
- lane closure: normal closure steps 1-5,7 in lane; NO merge (coordinator merges); end state `status=done` only after merge (lane sets `--next coordinator` and blocker `ready to merge`).

[SYNC in lane] `git merge --no-ff <base>` into lane branch, commit. code conflict→Fix Forward task "Resolve merge vs <base>"→review (conflict diff only)→tester (verify of tasks touching conflicted files). `.alucidmem/` conflicts: distinct files merge clean; same record edited on both sides→resolve manually, then `alucidmem verify`.

[MERGE — coordinator, one lane at a time; order=wave then lower NNN; deps merged first]
1 lane ready: epic blocker `ready to merge`, checklist done, `git -C <path> status --porcelain` empty.
2 in lane tree: sync with base (above). 3 full suite once, quiet (merge validation); fail→lane task "Fix merge-validation", STOP merge (Fix Forward, never revert).
4 on base: `git merge --no-ff spec/<id>-<slug>`; conflict because base moved→abort, goto 2.
5 apply deferred `PROPOSE` records (architect), `alucidmem verify`, `alucidmem gc` dry-run; `handoff --epic <id> --status done`; update `lanes/<batch>` status; `git worktree remove <path>` (clean only); branch kept.
6 notify other active lanes "sync recommended"; wave done & next planned→START.
Residual risk: semantic conflicts invisible to git→only suite+contracts in preflight catch them.

[STATUS] coordinator: `alucidmem epics --dir <worktree>` per lane (1 line/lane: step,next,blockers) + per lane `git rev-list --count <base>..<branch>` + `git merge-tree` vs base + pair merge-trees in same wave; alerts only.
[ABORT] `/asdd-skill lanes abort <id>` (emergency): gate human; `git worktree remove`; epic `--status archived`; dependents→re-run P5; branch kept.
[MEASURE] DEV_LOG of project: record per batch `lanes=<N> wall/tokens vs seq estimate` when available; if 4 lanes lower success (rejects/fails up) vs seq→director lowers cap to 2 for that project (`ref/lanes-policy`).
[NEVER CHANGES] cycle, human gates by tier, Fix Forward, Sentinel, Test Budget, per-task commits, file ownership, guardrails.
