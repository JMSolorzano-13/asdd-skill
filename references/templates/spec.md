# templates/spec.md — body of `save --type feature --topic spec/<id> --owner planner --scope epic:<id>`. Owner @planner. Every code line traces to a US.
```
spec: <id> | status: draft|approved|in_progress|completed | impact: <i> | size: <s> | priority: P0|P1|P2
source: epic/<slug>|none | ticket: <id|url|none> | td: <TD-NNN|none> | kpi: <1 measurable metric>
summary: problem / solution / impact (≤3 short lines)

## US
US-001 <title>: As a <user>, I want <action>, so that <benefit>. AC: [ ] <testable> (repeat)

## Acceptance Scenarios (Gherkin) — executable contract
rules: observable behavior only; every Then = 1 measurable outcome (exact status+field, exit code, DB count, file state); concrete values; counts by risk+tier (cycle.md G1).
Feature: <name>
  Scenario: <primary goal>
    Given <state> When <action> Then <measurable>
  Scenario: Limit Case — <boundary>
  Scenario: Error — <bad input|unauthorized>

## Verify (5-minute check — MANDATORY)
- run: <command(s)>  expect: <observable>
- kpi: <metric> target <x>

## Metrics
<metric | target | how measured>

## Constraints | Out of scope
<technical, business | excluded>
refs: <rule|adr|function_rule ids>
```
direct track: only `spec: goal: acceptance: files: risk: verify:` (5 lines).
