# Adaptation: existing code, evidence and the context budget

TRACER assumes the MEV is specified before code exists. Most work starts on
code that already exists, without specs, written by people who left, and
read by agents with a limited context. This adaptation answers how to start
TRACER on such code without guessing what it does, and without spending the
agent's context reading files.

It keeps the ten principles and plugs into TRACER at the same two points as
every adaptation: the unit of work is the slice, and the moment to change
the rules is the end of a slice or sprint.

## 1. The problem

- **No specs.** The behaviour lives only in the code and in people's heads.
  Principle 3 (spec before code) has nothing to change.
- **Guessing.** An agent reads a few files, infers what the system does and
  changes it on that inference. The inference is wrong where it matters.
- **Context spent reading.** The agent reads files to orient itself and runs
  out of context before it writes anything.
- **Code that looks unused.** Someone deletes it from a static reading; it
  was called by reflection, a job or a configuration.
- **Changes without a net.** No tests describe today's behaviour, so nobody
  knows which change broke what.

## 2. Principles of this adaptation

1. **Evidence over inference.** What the code does is known only from one
   of three kinds of evidence (section 3); everything else is a hypothesis.
2. **Orient once, then ask.** The agent reads an orientation file first and
   then asks by symbol; it reads a file only to edit it.
3. **Characterise before changing.** Before a slice changes behaviour, a
   test pins today's behaviour.
4. **The MEV is a delta.** Existing behaviour becomes specs; the MEV is
   written as what changes on top.

## 3. Three kinds of evidence

| Evidence | Kind of tool | Answers | Does not answer |
| --- | --- | --- | --- |
| **Index** | A code index or call graph | What exists, who calls whom statically, what a change impacts | What really runs |
| **Traces** | A run-time tracer | What runs for a given action, with what values, in what order | What was not exercised |
| **Structure** | A structural-metrics tool | Size, complexity, coupling, hotspots | Behaviour |

Each question has one kind of evidence; the agent uses the cheapest one that
answers it. Each claim in an orientation file or a spec names its evidence
and its date.

## 4. The orientation file

One file per repository, under 100 lines ([template](../../templates/orientation.md)):
what the system is, how to install, run, test and trace it, entry points,
main flows, risky areas, known failing tests, and what is unknown. Every
line comes from a tool result or a run. It is read before any tool, and
corrected in the slice that finds it wrong.

## 5. Which evidence at which moment

| Moment | Evidence |
| --- | --- |
| Starting on a repository | Orientation file; structure for hotspots |
| Writing specs of today's behaviour | Traces of each main flow, joined to the index |
| Planning a slice | Index for impact |
| Before a slice changes behaviour | Traces of the flows it touches, then characterisation tests |
| Reviewing a slice | Index impact of the diff; structure verdict on touched files |
| Removing code | Traces (section 7) |

## 6. From code to specs

1. **Orient** (section 4).
2. **Trace** each main flow through the real entry point.
3. **Characterise:** a test per flow that asserts today's output, right or
   wrong. A wrong behaviour is marked as such, not fixed in the same step.
4. **Reverse-engineer specs** from traces and tests: requirements and
   scenarios of what the system does today.
5. **Curate** with the outcome owner: keep, mark as wrong, or mark as
   unknown. Unknown is allowed; invented is not.
6. **Link** code and tests to the specs.
7. **Define the MEV as a delta:** ADDED, MODIFIED and REMOVED requirements on
   top of the curated specs. Only the parts the MEV touches need specs; the
   rest stays unspecified and out of bounds.

## 7. Unused code

Code is sorted in three groups, never two:

- **Executed:** a trace reached it.
- **Not seen:** the traces covered its file's entry points and it did not
  run. A removal candidate.
- **No evidence:** nothing reached its file. Not a candidate; trace more.

A removal leaves in a slice of its own, with a spec change, and passes the
removal gate.

## 8. The context budget

- The orientation file and one query by symbol replace reading files.
- A slice that needs more than a handful of files read in full is too big,
  or the orientation file is missing something.
- Large outputs (traces, logs) are summarised by the tool, not read raw.

## 9. Metrics

| Metric | Shows |
| --- | --- |
| Files read before the first edit, per slice | Whether orientation works |
| Behaviour changes without a characterisation test | Changes made blind |
| Specs marked unknown, per area | Where knowledge is missing |
| Escaped regressions in characterised vs uncharacterised areas | Whether characterisation pays |

## 10. Edge cases

| Situation | Response |
| --- | --- |
| The system cannot be run locally | Trace in the closest environment that can, with a person's OK; until then, specs are marked as coming from the index only |
| No tracer exists for the language | Logs at entry and exit of the functions under study, removed after; record it as weaker evidence |
| Characterisation finds a bug | Record it as a spec marked wrong; fixing it is a spec change through the filter |
| The code is too large to specify | Specify only what the MEV touches and the boundaries around it |
