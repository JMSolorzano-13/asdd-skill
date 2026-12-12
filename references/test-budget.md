# test-budget.md — @architect sets test volume per task. Cuts VOLUME, never Gherkin gate, review checklist, Fix Forward, Sentinel. AI-only. (ported from sdd 1.12, proven; changes marked ★)

[1 FIELDS — tasks record] `Test: risk=low|med|high verify=smoke|targeted|scenarios max=N` + `Covers: [scenario names]`. architect only. missing→defaults §5.
[2 RISK] high=auth/authz, money, data mutation/migration, new API/DB contract, security-sensitive, linked security debt. low=ALL: ≤1 file, no new contract, no high criteria, area already covered (config/copy/docs/refactor). med=else. doubt→med.
[3 VERIFY] smoke=typecheck/build+existing tests of touched files+task's own tests. targeted=smoke+tests of direct callers/callees (★`code callers NAME`|`code refs NAME`, imports). scenarios=targeted+all Covers at lowest sufficient level. defaults low→smoke, med→targeted, high→scenarios; lower only w/ 1-line reason; never above scenarios.
[4 MAX new tests/task] low≤1 | med≤3 | high≤#Covers+1; always ≥#Covers. ★BUG: regression test mandatory (fails pre-fix, passes post-fix), inside max (≥1).
[5 FALLBACK] field missing→risk=med verify=targeted max=3 Covers=task's US scenarios. old constitution V (">80%","all fns")=intent not quantity; budget is authority.
[6 ONE SCENARIO=ONE TEST at lowest level] unit<integration<HTTP/CLI<browser; browser only if Then unobservable below UI. Owner=task in `Covers:`; implementer writes, tester RUNS (never rewrites|duplicates). scenario in no Covers→architect error at plan time.
[7 NEVER] full-suite (except merge validation + lane merge) | coverage-% targets/gates | coverage matrices | re-testing untouched areas | exploratory tests outside Covers/budget | re-running passing tests in Fix Forward.
[8 TIME+OUTPUT] DEV ≤2 min, CERT ≤10 min; exceeded→stop, partial report, no scope widening. quiet reporters, failures only, tail ≤40 lines.
[9 LEVELS] DEV every task (or group). CERT once/epic after last task, only if ≥1 risk=high: those tasks' Covers + 1 happy path of the epic's main US. Gherkin gate: before closure every scenario proven by a passing test (owner's test counts; re-run only if code under it changed).
[10 FIX FORWARD RE-TEST] failed test(s)+same-file neighbors only; widen only if patch touched outside failed area.
[11 GROUPS] union of group tasks' verify + all Covers once/group, cap 2 min×tasks (max 8).
[12 TIER ★] light impact: low/med tasks default one level lower allowed with 1-line reason; never below Covers. risk=high unchanged in every tier.
[13 BROWSER] only when Then unobservable below UI or CERT critical journey. Use Playwright via CLI/API (never the Playwright MCP): `playwright test` with `launchOptions.executablePath=$BRAVE_PATH`, headless, if env present; else bundled Chromium (`npx playwright install chromium`); install fails→manual certification G6. Never blocks planning; never speculative install.
