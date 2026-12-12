# templates/guardrail.md — body of `save --type guardrail --topic gr/<slug> --owner architect --scope project`. CHECK mandatory. ≤40 active. Body `scope:` = path globs it guards; it is NOT the CLI `--scope` flag (that accepts only `project` or `epic:<id>`).
```
rule: <1 line, prohibition>
scope: <globs|all>
CHECK: <command|pattern|observable>
why: <1 line>
```
