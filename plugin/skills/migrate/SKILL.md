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
disable-model-invocation: true
---

# /tracer:migrate

Migrate: $ARGUMENTS

The reasons are in the evidence adaptation:
https://github.com/Rixmerz/tracer/blob/main/docs/adaptations/evidence.md

A migration is a slice like any other, with one more obligation: what the
old code did is the specification, whether or not anyone wrote it down. You
do not read the old code to learn what it must do: you run it, record it, and
hold the new code to the recording. To re-implement it you may read the one
symbol being migrated (`get_symbol_source`), never its file.

Each rule migrates in its own slice. Never migrate two rules in one, and
never mix a migration with a change of behaviour: a behaviour the client
wants different is a spec change, decided by `/tracer:scope`, in a slice of
its own after the migration.

## 1. Ready

- `docs/tracer/orientation.md` exists and you read it. If not, `/tracer:orient`.
- The rule has a requirement. If the old code has no spec, propose one from
  the code (livespec `propose_specs_from_codebase`) and have the outcome
  owner accept it. Creating it needs `create_spec` and `link_spec_symbol`,
  visible only when the workspace already has specs or the server runs with
  `LIVESPEC_PLUGINS=spec`. Link with `link_spec_symbol` (no source edit) or
  an `@spec:` annotation (a source edit, which belongs to the slice).
- You know what the old code touches, from queries and not from reading:
  `analyze_impact(target_type="symbol", target=<qname>)` (who depends on it)
  and `find_data_access(qname=<qname>, include_callees=True)` (which tables
  it and what it calls read and write). Every table is named in the slice.
  Every caller is named too, and the caller list is the union of
  `analyze_impact` and the callers seen at runtime after ingesting a trace
  of each entry point that can reach the rule, plus one text search for the
  method name when the rule is a method called through attributes (a proxy
  such as `current_user` hides it from the graph) or imported through a
  module that re-exports it. A caller that only a trace shows is the nearest
  traced ancestor, not always the direct caller. A list with only tests in
  it is a warning sign, not a result.
- You know whether it is one of several copies: livespec
  `find_clone_clusters` on its path. If it is, the slice says which copies
  move with it and which stay.

## 2. Characterise

1. List the inputs that exercise the rule: its success path, each failure
   path of its critical flows, and the edges the old tests or the outcome
   owner name. If nobody can name them, stop and ask; do not invent them.
2. Run each one through the old code under flowtrace and keep the traces in
   `docs/tracer/characterisation/<rule>/`, one file per input, with the
   command that produced each. `flowtrace run -o <file>` starts a fresh file
   on each run, so use one file per input per run.
   Always characterise one level above the rule: the caller, the entry point,
   or a small driver kept with the characterisation files that calls the
   rule and returns what it returned or changed. A trace whose only content
   is the rule's own span compares nothing once the renamed span is in the
   ignore list. A rule that acts by writing state leaves nothing in a trace
   of itself; the driver returns the state it changed. The proof is as
   strong as what the driver returns; the slice names what it does not
   observe. Keep driver scripts with the characterisation files.
   They are indexed like any other code: name their directory in the slice
   and ignore their symbols in dead-code lists (`find_dead_code(path=<code
   dir>)` avoids them).
   In a compiled language the driver is a test in the test tree, built with
   the project. Check the first trace is not empty: a build tool that forks
   its test process (Maven surefire, Gradle workers) may leave the tracer
   behind. Record the working trace command in the slice.
   A test that passes untraced and fails traced means the tracer ran a
   `__repr__` with a side effect while recording an argument: in Python, run
   with `FLOWTRACE_SAFE_REPR=1`, for both the old and the new traces.
3. Run every input twice and compare the two runs with `flowtrace diff`. If
   the same code differs from itself, a value is volatile (a clock, an id, a
   random number, a generated class name such as a mock's): add it to the
   ignore list, with its reason, until two
   runs of the old code are the same. A characterisation that does not match
   itself proves nothing. When what differed was an order (of checks, of a
   set), run a third time: two runs can agree by chance.
4. Check coverage: livespec `ingest_traces(trace_path=<file or list>,
   dry_run=False)`, then `find_dead_code(path=<dir>)` on the old code's
   path. A symbol of the rule that is "not seen" is a path your
   inputs do not exercise. Add the input, or record in the slice that the
   path is not characterised and why.

## 3. Build

Build the new code as `/tracer:slice` says: tests first, from the
requirement's scenarios. The new code and its tests link to the **same
requirement** as the old code. Until the last step both exist, and the old
one still serves.

## 4. Prove them equal

1. Run every characterised input through the new code under flowtrace,
   through the same driver or caller, with both implementations present.
2. `flowtrace diff` each new trace against its characterisation, comparing
   behaviour at the boundary the rule is called from: the same arguments
   give the same result and the same errors. Calls inside the rule differ
   by design (the renamed inner calls); list them in the ignore list, by
   name, each with its reason. The ignore file is a JSON object, not a list:
   `{"ignoreMethods": [{"name": "<method>", "reason": "<why>"}]}`. Before trusting the comparison, run one
   negative control at the driver, which executes the new rule: a
   deliberately wrong new rule must come out different. Entry points still
   run the old rule until the switch, so repeat the control through one real
   entry point right after step 5.1, then restore the correct rule. An
   ignored method hides everything it calls: if the control through the
   entry point comes out equal, that trace does not observe the rule (a
   mocked layer, an ignored subtree). Say so in the slice; the proof then
   rests on the driver alone.
3. Every difference left is one of three things, and you say which:
   - a **regression**: fix the new code;
   - a **bug in the old code** the new one does not repeat: stop, show it to
     the outcome owner, and record their decision in the decision log;
     never decide alone that the old behaviour was wrong;
   - **volatile**: add it to the ignore list with its reason.
4. The slice's gates run as always. The regression gate is this comparison.
   If delta-cube `cube_review_changes` says "worse" for a file the migration
   only added an import or a call to, record the finding and its cause in the
   slice and go on. If it says "worse" for the new code itself, fix it before
   the switch.

## 5. Switch and remove

1. Point the callers at the new code. Then repeat the comparison through
   each real entry point against its characterisation, before anything is
   removed. Reindex; livespec `who_calls` on the old entry symbol returns
   nothing but the characterisation driver, if it still calls the old code.
   This proves something only if `who_calls` listed the callers before the
   switch; if it listed none then, repeat the text search of step 1 instead.
2. Traces recorded before the switch still show the old code running. Before
   checking that the old code is "not seen": remove those sources
   (`ingest_traces(remove=True, trace_path=[...])`, naming the pre-switch
   traces, including any whole-suite trace from orientation), reindex, then
   ingest only the traces run after the switch. Either proof that the old
   code is unused is enough: `find_dead_code(path=<dir>, include_public=True)`
   lists it, or `quick_orient` on it shows no callers and no runtime calls.
   The dead-code list leaves out a symbol that is still linked to a spec, as
   the old code is until step 3, and some languages protect exported symbols,
   so the second proof is the one that always works. If `find_dead_code` lists the
   old symbol under `rescued` with `stale_evidence`, that is this case. Update the
   orientation's "Evidence" line to say its traces were replaced; its coverage
   number falls until the same tests are traced again (the whole suite, or
   on a large repository the capability's tests), which is the last act of
   the slice.
3. Remove the old code in this slice. Its requirement now links only to the
   new code and its tests. Then run the removal gate (`slice` skill, gates
   table) for the old names: every spelling of the old code returns zero hits
   in every repository, the database, the deployed build and production,
   except tests and the record of the removal. Write each command and its
   empty output in the slice.
4. livespec `audit_coverage`: the requirement is implemented and tested, and
   no untraced code was left behind.

## 6. Close

Record in the slice: the characterisation files, the ignore list with its
reasons, the differences found and how each was settled. Never regenerate
the characterisation traces once edits begin: line numbers shift and the
old traces stop matching locations. After each edit, reindex and ingest only
the new traces; `ingest_traces(remove=True)` with specific paths removes only
those sources. Update `docs/tracer/orientation.md`: the capability's symbols
changed, and the rule list under the capability (fill it on the first run
for that capability, then mark each rule `migrated`).

A migration is finished when `audit_coverage` reports every migrated rule
implemented by new code with a test, and no old code remains that a trace
reaches. Report that number after each slice: rules migrated, rules left, counted from the rule list.
