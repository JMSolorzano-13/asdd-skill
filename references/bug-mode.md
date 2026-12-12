# bug-mode.md — `/asdd-skill fix "<symptom>"`. Reproduce BEFORE fixing. AI-only.
Principle: a bug fixed without a failing-then-passing test returns. Evidence over belief.

[0 SIZE] director sizing.md with symptom; most bugs=trivial|normal. R≠none (auth,money,data,contract)→≥normal. closed epic regression→new epic `fix`, links `spec/<old-id>` in `refs`.
[1 INTAKE] `save feature bug/<id>` (templates/bug.md): symptom verbatim, env, ticket|none, impact tier. epic opened (mode=BUG via task text `BUG: ...`).
[2 REPRODUCE FIRST — mandatory gate before any fix]
 a pack(role planner, query symptom words) + `search debug/signatures` (known signature?) + `code find|callers` on suspected area.
 b write the smallest failing proof: automated test (lowest level) | script | curl/CLI sequence with literal expected vs actual. run it; capture output (quiet). It MUST fail for the stated reason.
 c cannot reproduce after ≤3 distinct attempts→ask user for data (≤3 Qs). still no→mark `unreproduced`: no "fixed" claim; any change=hypothesis fix, closure needs G6 manual certification; record in `bug/<id>`.
[3 HYPOTHESES] 2-4 ranked with evidence+targeted checks (logs, `code callers`, git blame/log of area). confirm root cause by evidence, not narrative.
 gate: heavy tier→human `confirm root cause`; else auto (`AUTO G1b <evidence>`).
[4 PLAN] remediation only: no features, no refactor beyond fix. tasks: (1) fix (2) regression test = the reproduction made permanent (fails pre-fix, passes post-fix; counts in max, ≥1). impact analysis: `code callers NAME` for changed symbols; risk surface list. bigger problem found→pause, raise to user; never silent scope growth. design flaw→`adr`.
[5 FIX+PROVE] autopilot loop. tester must show: regression test RED on pre-fix commit (or recorded output from step 2b) and GREEN now; risk-surface tests green. no RED evidence→FAIL.
[6 CLOSE] `save log debug/signatures` row: `symptom|file|cause|fix|test` (≤1 line, compact at 200); constitution gap→`RULE+`; `bug/<id>` updated with root cause + test path; `alucidmem verify`; normal closure.
[hotfix] `fix` on a closed epic's area is the hotfix path; security-first ordering; same gates by tier.
