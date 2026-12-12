# commands.md — behavior of small commands. Big ones: sizing.md (new), bug-mode.md (fix), init-new.md, adopt.md, lanes.md. AI-only.

[continue] no args: `alucidmem epics` → active epic(s). 1 epic: `pack role=<epic.role> epic query=<task>`; announce; load role prompt; continue at `next`. `next=human:Gk`→re-present that gate. `next=human:BLOCKED`→print blocker, ask user how to proceed. several epics→director coordinator view (lanes.md [STATUS]). none→`alucidmem timeline --limit 5`; ask what is next.
[status] 1 line per epic: `<id> role step next size/impact lane budget` + blockers + pending gates + `alucidmem status` counts + `verify` summary (errors|warnings only).
[amend <epic> "<change>"] architect impact (`code callers`, tasks affected) → planner approves (human if impact heavy) → `save spec/<id>` revision line + tasks update → `handoff`. never silent scope growth.
[guardrail add "<rule>"] architect drafts `gr/<slug>` with a runnable CHECK (asks user only if the rule is not machine-checkable: then CHECK = review observable). cap 40. save; announce.
[skill list|propose|retire] list=`alucidmem search --type skill` summary. propose→project-skills.md [CREATE]. retire→director approves; supersede/archive via `gc --apply`.
[doc] renders human docs from records, on demand, never automatic:
 `doc dev-log`→`DEV_LOG.md` from `log/*` (reverse chronological, newest top; ≤10 lines per epic entry).
 `doc stack`→`TECH_STACK.md` from `stack/main` (+quality profile summary, commands).
 `doc adr`→`ARCHITECTURE_ADR.md` from `adr/*` (executive why, not a tutorial).
 `doc spec <id>`→ closure brief + spec summary in user's language (STE100, mermaid if flow changed, ≤40 lines).
 header on generated file: `generated from alucidmem on <date>; edit records, not this file`. Output paths: project root unless user says otherwise. These files are optional views; records remain truth.
[verify] `alucidmem verify`; summarize errors/warnings; fix errors (stale→touch|supersede; anchor_missing→update record or code ref). [gc] `alucidmem gc` dry-run → show plan → `--apply` only on user ok (director may apply when plan is only log compaction/stale marking).
[update] 1 read `asdd/version`; equal→"up to date". 2 behind→apply additive migrations listed in the skill DEV_LOG.md "Migrations" section (new fields default; never rewrite specs/rules/adr/log) + `alucidmem migrate` + `alucidmem verify`. 3 save `asdd/version`. 4 print summary.
[lanes status|abort] lanes.md [STATUS],[ABORT].
[from-grill <plan> [<epic>..]] 1 `.grill/plans/<plan>/handoff.md` present→replay each block `--- save type=<t> topic=<k> owner=agrill scope=<s> ---` with `alucidmem save` (idempotent; skip if identical). records already in alucidmem→skip. 2 list `feature epic/<plan>-*` (or the named epics) ordered by deps/priority. 3 director sizes each (sizing.md [9]); epics>1→lanes decision. 4 each epic links `source: epic/<slug>` in its spec. agrill `open_questions` seed planner discovery; `eval` seeds `Verify:`. plan record with `group`/`order`/`siblings` (agrill>=0.2.0, idea split in several plans)→take epics of the plan being handed only; mention sibling plans as later work, never pull their epics.
[unknown command] print command list (SKILL.md), 1 line.
