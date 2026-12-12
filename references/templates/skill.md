# templates/skill.md — body of `save --type skill --topic skill/<name> --owner architect --anchor <path#ExemplarSymbol>`. ≤250 tokens. CHECK mandatory.
```
when: <trigger, 1 line>
do: 1.<step> 2.<step> 3.<step>        # ≤8 imperative steps
files: <paths|globs created or touched>
reuse: <symbols/helpers to call, not rewrite>
CHECK: <command|observable proving the recipe was followed>
refs: <rule|adr|function_rule ids>
```
example:
when: new REST endpoint in api/
do: 1.copy api/orders.py#create_order shape 2.handler thin, logic in services/ 3.schema in schemas/ 4.map errors via errors.to_http 5.add route test per Covers
files: api/<name>.py, services/<name>.py, schemas/<name>.py, tests/api/test_<name>.py
reuse: errors.to_http, auth.require_user, db.session
CHECK: pytest tests/api/test_<name>.py -q && rg -n "require_user" api/<name>.py
