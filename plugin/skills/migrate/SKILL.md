---
name: migrate
description: >-
  Move a rule or a capability from old code to new code under TRACER without
  changing what it does: record its behaviour as a trace before touching it,
  build the new code in a slice, prove both behave the same, and only then
  remove the old code. Use when the user asks to migrate, port, rewrite,
  replace, modernise or strangle legacy code, to move a module to a new
  framework or language, or to delete code that was replaced.
argument-hint: "[the rule, endpoint or capability to migrate]"
---

# /tracer:migrate

Migrate: $ARGUMENTS

The reasons are in the evidence adaptation:
https://github.com/Rixmerz/tracer/blob/main/docs/adaptations/evidence.md

A migration is a slice like any other, with one more obligation: what the
old code did is the specification, whether or not anyone wrote it down. You
do not read the old code to learn what it does. You run it, record it, and
hold the new code to the recording.

Each rule migrates in its own slice. Never migrate two rules in one, and
never mix a migration with a change of behaviour: a behaviour the client
wants different is a spec change, decided by `/tracer:scope`, in a slice of
its own after the migration.

## 1. Ready

- `docs/tracer/orientation.md` exists and you read it. If not, `/tracer:orient`.
- The rule has a requirement. If the old code has no spec, propose one from
  the code (livespec `propose_specs_from_codebase`), have the outcome owner
  accept it, and link the old code to it (`@spec:`).
- You know what the old code touches, from queries and not from reading:
  livespec `analyze_impact` on its entry symbol (who depends on it) and
  `find_data_access` on it with `include_callees` (which tables it and
  what it calls read and write). Every caller and every table is named in the slice.
- You know whether it is one of several copies: livespec
  `find_clone_clusters` on its path. If it is, the slice says which copies
  move with it and which stay.

## 2. Characterise

1. List the inputs that exercise the rule: its success path, each failure
   path of its critical flows, and the edges the old tests or the outcome
   owner name. If nobody can name them, stop and ask; do not invent them.
2. Run each one through the old code under flowtrace and keep the traces in
   `docs/tracer/characterisation/<rule>/`, one file per input, with the
   command that produced each.
3. Run every input twice and compare the two runs with `flowtrace diff`. If
   the same code differs from itself, a value is volatile (a clock, an id, a
   random number): add it to the ignore list, with its reason, until two
   runs of the old code are the same. A characterisation that does not match
   itself proves nothing.
4. Check coverage: livespec `ingest_traces`, then `find_dead_code` on the
   old code's path. A symbol of the rule that is "not seen" is a path your
   inputs do not exercise. Add the input, or record in the slice that the
   path is not characterised and why.

## 3. Build

Build the new code as `/tracer:slice` says: tests first, from the
requirement's scenarios. The new code and its tests link to the **same
requirement** as the old code. Until the last step both exist, and the old
one still serves.

## 4. Prove them equal

1. Run every characterised input through the new code under flowtrace.
2. `flowtrace diff` each new trace against its characterisation, comparing
   behaviour at the boundary the rule is called from: the same arguments
   give the same result and the same errors. Calls inside the rule differ
   by design; list them in the ignore list, by name, each with its reason.
3. Every difference left is one of three things, and you say which:
   - a **regression**: fix the new code;
   - a **bug in the old code** the new one does not repeat: stop, show it to
     the outcome owner, and record their decision in the decision log;
     never decide alone that the old behaviour was wrong;
   - **volatile**: add it to the ignore list with its reason.
4. The slice's gates run as always. The regression gate is this comparison.

## 5. Switch and remove

1. Point the callers at the new code. Reindex; livespec `who_calls` on the
   old entry symbol returns nothing.
2. Run the flows once more under flowtrace and ingest: the old code is
   "not seen" in a trace that reached its file, or its file was not reached
   at all and nothing calls it.
3. Remove the old code in this slice. Its requirement now links only to the
   new code and its tests.
4. livespec `audit_coverage`: the requirement is implemented and tested, and
   no untraced code was left behind.

## 6. Close

Record in the slice: the characterisation files, the ignore list with its
reasons, the differences found and how each was settled. Update
`docs/tracer/orientation.md`: the capability's symbols changed.

A migration is finished when `audit_coverage` reports every migrated rule
implemented by new code with a test, and no old code remains that a trace
reaches. Report that number after each slice: rules migrated, rules left.
