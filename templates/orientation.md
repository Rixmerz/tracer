# Orientation

Keep it under 100 lines. Write only what a query does not answer in one
call. Every line comes from a tool result or a run, never from a guess; what
is not known is written as "unknown", with how to find out.

```markdown
Describes: <commit> on <date>
Evidence: index <date> · traces <date, what was run> / none · structure <date> / none

## What it is
<two lines: what the system does and for whom>

## Run and test
- Install: <exact command>
- Run: <exact command>
- Test: <exact command> · <how long> · <failures already there>
- Trace: <exact command that runs it under the tracer, with its prefix>

## Entry points
- <endpoint, command or job> → <symbol>

## The files that matter
| File | Why it matters | State |
| ---- | -------------- | ----- |
| <path> | <central / changes often / holds the rule> | <grade, worst finding> |

## Documentation
- <doc path> · cites <number, e.g. "27 tools"> · re-measured by <exact command> · names <commands, routes, env vars, tools, runtimes>
- <doc path> · no numbers · names <what it describes>
- Removed or renamed names to grep across the docs: <list, or none yet>
- Numbers not re-measured here: <list with the reason, or none>

## Removal places
- <repository, database, deployed build or production address> · read by <exact command> · built from <commit, or "not measured" with the reason>

## Data
- <table>: written by <symbols> · read by <count>

## Copies
- <representative symbol> · <copies> · <what differs between them>

## Capabilities
- <capability>: <main symbols> · specs <where> · characterisation <trace> / none
  - <rule> → <symbol> · migrated / not yet   (per capability being migrated; filled by the migration step)

## Runs, does not run, unknown
- Trace coverage: <symbols with hits> of <symbols in non-test code> · generated files skipped by the index: <count> · entry points no trace exercised: <list>
- Executed: <count>
- Not seen in a trace that reached its file: <count> · <where the list is>
- No evidence: <count> · <which flows would cover them>
- Not a partition: executed counts every symbol that ran; the other two count only symbols with no static caller.

## Traps
- <what the static graph cannot see here: dynamic dispatch, injection, generated code, proxies>
- <not-seen symbols a framework calls (registering decorator, signal, CLI command, template filter): not removal candidates>
- <a trap confirmed by one symbol read or one text search is marked (read) or (search)>
- <what the traces do not cover>
- <what must not be touched, and why>

## Corrections
- <date · slice · what the map had wrong>
```
