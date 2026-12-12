# templates/tasks.md — body of `save feature tasks/<id>`. Owner @architect. Executable by @implementer without ambiguity. Coarse tasks, terse DoD.
```
tasks: <id> | total: <N> | effort: <h>
groups: G1[#1-#3] G2[#4]          # execution-loop.md [GROUPS]
deps: <chain; Parallel waves marked>

### Task #N — <name>
DoD: [ ] <≤3 one-line deliverables, incl budgeted tests pass + reviewed>
US: US-NNN | deps: none|Task #N | effort: <h>
Test: risk=low|med|high verify=smoke|targeted|scenarios max=N      # test-budget.md
Covers: [<scenario names owned>]        # each scenario in exactly 1 task
Skill: [<skill/name>]                    # project skills to apply
Reuse: [<symbol|skill|path#Sym>]         # existing code to call
Files: [<paths>]                         # EVERY task
Parallel: Pn                              # only if independent+Files disjoint, ≤3/wave
Group: Gn
Challenge→impl: <≤3 Qs>                   # risk=high only
Notes: <gotchas>
(repeat)

## summary
| # | name | effort | deps | status |   + critical path
```
