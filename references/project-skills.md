# project-skills.md — skills created+managed per project by @director+@architect. Records `type=skill` in alucidmem. AI-only.
Purpose: homologate code, stop duplicates, cleaner code, same function. A project skill=recipe for a recurring task in THIS project (add endpoint, new page, DB migration, background job, test fixture, error mapping).
Distinct from global skills (installed in the IDE): those are generic; project skills encode local conventions and point to exemplar code.

[OWNERSHIP]
@architect: sole author+maintainer (create, merge, update, retire). Also generates project context+docs in alucidmem.
@director: approves need (no skill without ≥2 occurrences or explicit user request), resolves conflicts between skills, enforces cap. 
user: may request `/asdd-skill skill propose "<recipe>"`; architect drafts, director approves.
implementer|review: consume only. Implementer may `PROPOSE skill/<name>` in epic decisions when it meets the 3rd repetition; architect decides at closure.

[RECORD] `save --type skill --topic skill/<name> --owner architect --anchor <path#ExemplarSymbol>` body (templates/skill.md):
```
when: <trigger, 1 line>
do: 1.<step> 2.<step> ...        (≤8 steps, imperative)
files: <paths|globs created/touched>
reuse: <symbols/helpers to call, not rewrite>
CHECK: <command|observable proving the recipe was followed>
refs: <rule|adr|function_rule ids>
```
≤250 tokens each. `CHECK:` mandatory (agent rule: never save without it; `alucidmem verify` flags `skill_missing_check` as error). Exemplar anchor mandatory when code exists (drift→stale→re-verify).

[CREATE protocol]
1 need: repeated pattern seen (≥2) | user request | constitution gap.
2 no-duplicate: `alucidmem search --type skill <words>` + check near-duplicate report from `verify`; overlapping→update existing|merge, never add.
3 constitution alignment: contrast with `rule`+`guardrail`; contradiction→fix skill or raise `RULE+`.
4 result proof: run CHECK once on exemplar; must pass. A skill that cannot be verified is not saved.
5 director approves (log `DEC skill+ <name>`); cap `max_skills` (default 12): at cap→merge|retire first.
6 save; `handoff` decision `skill+ <name>`.

[USE] `pack` returns relevant skills (planner,architect,implementer,review,tester) by query; never load all. architect cites skills in tasks (`Skill: <name>`); implementer applies; review checks CHECK + deviation.
[CLOSE — architect pass at every closure, ≤1 min]
- used this epic? bump nothing (no counters); stale (`verify` anchor_drift)→re-validate exemplar, `touch` or supersede.
- contradiction with new `RULE+`/ADR→update skill.
- unused over last N=5 closures (`search`+epic logs)→propose retire; director approves; `alucidmem gc --apply` archives (never deleted).
- duplicates reported by `verify`→merge.
[LIMITS] cap 12 active; each ≤250 tok; pack budget bounds what loads; query keeps it to the relevant few. Skill growth without CHECK or without exemplar=defect.
[EXPORT] rendering a skill as an IDE skill file is optional, manual: copy body into `<tool skills dir>/<project>-<name>/SKILL.md`; source of truth stays the record.
