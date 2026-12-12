# templates/bug.md — body of `save feature bug/<id>`. Owner @planner. Reproduce first (bug-mode.md).
```
bug: <id> | status: investigating|confirmed|reproduced|unreproduced|fixed | priority: P0|P1|P2 | impact: <i>
symptom (verbatim): <...> | env: <...> | ticket: <id|none>
repro: <test path|script|command> expected: <x> actual: <y> evidence: <captured output ≤10 lines>
hypotheses: | # | hypothesis | for | against | verdict |
root cause: <1 statement> | evidence: <...> | introduced: <spec/task|pre-existing>
affected: <file/module — how> | risk surface: [<adjacent behavior>]
acceptance: [ ] symptom gone [ ] regression test RED pre-fix/GREEN post-fix [ ] risk surface green [ ] signature row saved (`debug/signatures`)
constitution impact: no|yes → `RULE+ <rule>`
resolution: tasks | regression test path | adr (if design flaw) | closed <date>
```
