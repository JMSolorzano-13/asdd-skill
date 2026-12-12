# templates/plan.md — body of `save feature plan/<id>`. Owner @architect. COMPACT: only new/decided; tables over prose; no restating spec.
```
plan: <id> | status: draft|final | date: <d>
approach: <≤3 lines>
touches: S=[shared surfaces] | out=[contracts defined] | in=[contracts consumed|unmerged] | rt=[db|port|fixtures|none]
## stack (only new/changed)
| component | tech | version | why |
## architecture
<2-3 line module list; mermaid only if flow nontrivial>
## dirs
<tree: modules + shared>
## data (per table: DDL + indexes + relations) | contracts (per endpoint: method path | req | res | errors)
## decisions
<non-obvious choice → adr/NNN-slug, 1 line>
## targets+security
<only numbers the spec states; security: actual values (hash, token expiry, rate limit)>
## testing strategy (≤5 lines)
<what high-risk+why; what deliberately untested; budget per tasks Test:/Covers:. no coverage-%>
## rollback
<migration/deploy rollback, if any>
## reuse
<existing symbols|skills this plan builds on>
```
