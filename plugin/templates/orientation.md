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

## Data
- <table>: written by <symbols> · read by <count>

## Copies
- <representative symbol> · <copies> · <what differs between them>

## Capabilities
- <capability>: <main symbols> · specs <where> · characterisation <trace> / none

## Runs, does not run, unknown
- Executed: <count>
- Not seen in a trace that reached its file: <count> · <where the list is>
- No evidence: <count> · <which flows would cover them>

## Traps
- <what the static graph cannot see here: dynamic dispatch, injection, generated code>
- <what the traces do not cover>
- <what must not be touched, and why>

## Corrections
- <date · slice · what the map had wrong>
```
