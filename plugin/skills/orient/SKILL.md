---
name: orient
description: >-
  First contact with an existing repository under TRACER: build the map an
  agent reads instead of the source. Indexes the code, finds the files that
  matter and the entry points, records what really runs from traces, sorts
  unused code into executed, not seen and no evidence, and writes
  docs/tracer/orientation.md. Use when work starts on existing or legacy code,
  when docs/tracer/orientation.md is missing or older than the code, when the
  user asks to understand, map, audit or onboard onto a repository, or before
  planning a migration or a clean-up.
argument-hint: "[path or capability to orient on; default: the whole repository]"
disable-model-invocation: true
---

# /tracer:orient

Build `docs/tracer/orientation.md` for: $ARGUMENTS

The reasons are in the evidence adaptation:
https://github.com/Rixmerz/tracer/blob/main/docs/adaptations/evidence.md

You are making the map that every later session reads first. Two rules hold
for the whole command: **read no file whole** (ask the tools, and read one
symbol when a query points at it), and **write nothing you did not get from
a tool result or a run**. One exception: a trap or a correction confirmed by
reading one symbol or by one text search may be written, marked `(read)` or
`(search)`; some traps are what the tools cannot see. What you could not
find out is written as "unknown", with how to find out.

Say at the start which of the three tools are available (livespec,
flowtrace, delta-cube). A missing one does not stop the command: its part
of the map says "not measured" and why.

**A large repository is mapped one capability at a time.** When the index
has more than about 5,000 symbols, or the test suite takes minutes, name the
capability and its directory first and scope every step to it: hotspots with
`path=<dir>`, the trace of that capability's tests only (tracing can run
fifty times slower and write a gigabyte per minute of tests; never trace the
whole suite), coverage from `find_dead_code(path=<dir>, summary_only=True)`
and not the repository-wide number. The map says which capability it covers;
the next capability adds its own section.

## 1. Index (livespec)

1. `index_project` on the repository root.
2. `get_project_overview`: languages, size, the most central symbols.
3. `find_endpoints`: the entry points. For a repository with none, the
   commands and jobs from its manifest. For a command-line program with no
   endpoints, list its subcommands from where they are registered (the
   argument parser or command framework), not only from the manifest.
4. `list_specs` with a small limit: whether specs exist at all.

## 2. Structure (delta-cube)

1. `cube_hotspots(project=<name or absolute path>)`; `project` is the
   project's name or its absolute path. If it says there is no snapshot, run the
   call it names once, then ask again.
2. Keep the ten rows. Do not open the files. The list leaves out migration,
   generated and test files by default; say so in the map.

## 3. What runs (flowtrace)

1. Find how the project is run and tested: its manifest, its CI file, its
   README. Run the test suite once without tracing and record how long it
   takes and what already fails.
2. Run it again under flowtrace (`flowtrace init`, then `flowtrace run`),
   with the package prefix set. A trace without a prefix records the
   frameworks and is useless: check the prefix before anything else if the
   file is huge or empty.
3. If the outcome owner can name the critical flows, run each one under
   flowtrace too, one trace per flow, and keep them under
   `docs/tracer/characterisation/`.
4. livespec `ingest_traces(trace_path=<file or list>, dry_run=True)`. Read
   how many events resolved: few means a wrong prefix or root; say so in the
   map and do not go on to step 4 with it. Otherwise ingest with
   `dry_run=False`. Then read coverage from `get_project_overview`,
   `runtime_evidence`: `symbols_with_hits_non_test` over `symbols_non_test`.
   Record it. Generated and vendored code must be out of the index before
   the number means anything; if `index_project` reports skipped generated
   files, record the count in the map. Low coverage does not stop the command; it
   means section 4's "not seen" list is weak. Compare `find_endpoints` with
   the trace and name the entry points no trace exercised.

Never open the trace file. Ask it: `log_open`, then `log_aggregate` or
`trace_tree` for the one thing you need.

## 4. Runs, does not run, unknown (livespec)

`find_dead_code(path=<dir>, summary_only=True)` gives `not_seen` and
`no_evidence` under `runtime`. A livespec without the `path` parameter
returns an error naming the valid ones: then use the whole list. `get_project_overview` gives the symbols that
ran (`runtime_evidence.symbols_with_hits`). `summary_only=True` returns
counts only: for the names, call once more without it and with `limit=10`.
Record the three counts:

- **Executed**: in use, never a candidate.
- **Not seen**: a trace reached the file and the symbol did not run, and
  nothing calls it. Candidates, each one for a slice of its own.
- **No evidence**: no trace reached the file. Not candidates. Name the flows
  that would cover them.

The counts are not a partition: executed counts every symbol that ran, the
other two count only symbols with no static caller. Say so in the map.

Before listing a not-seen symbol, check it for a registering decorator
(`@login.user_loader`, a signal handler, a CLI command, a template filter)
or a registration call that hands it to a framework
(`program.command(...).action(fn)`, `app.get(path, fn)`,
`emitter.on(name, fn)`), and for a path through a proxy or injection: a
framework calls these, so they are not candidates. Check each with
`get_symbol_source`. A class that is only ever constructed (`new X`) and
never traced may read "not seen" on tools that do not record construction:
confirm with one text search.

Without traces there is one count, and the map says that no removal may be
proposed from it.

## 5. Data and copies (livespec)

Counts first with `summary_only=True`, then one call each without it and
with `limit=10` for the names.

1. `find_data_access`: the tables the code touches, with how many readers
   and writers each has. Record the tables with more than one writer, with their
   writers; they are where a change surprises.
2. `find_clone_clusters`: how much of the code is copies. Record the largest
   clusters by their representative, so later sessions read one and not all.

## 6. Capabilities

For each capability the user works on (all of them only if they ask):
`search` for its words, `quick_orient` on the best match, and record its
main symbols. If the repository has no specs,
`propose_specs_from_codebase` and hand the proposal to the outcome owner;
do not accept it yourself.

## 7. Documentation

The documentation gate needs to know which files describe the system and
which numbers they cite. Find them with a text search (`(search)`), not from
memory:

1. List the files that describe the system: `README*`, `CHANGELOG*`,
   `CLAUDE.md`, `AGENTS.md`, and the architecture and handbook files under
   `docs/`.
2. For each one, search for the numbers it states (counts of tools, routes,
   commands, versions, coverage).
3. For each number, name the exact command that re-measures it. A number with
   no command is written as "not re-measured", with the reason; never copied
   into the map as current.
4. Record the names the docs use for the things the gate checks (commands,
   routes, env vars, tools, runtimes), so a removed name can be grepped later.
5. Record where the removal gate must search: each repository the product
   spans, the database (where the schema and stored data can be read), the
   deployed build and the address production serves, and the commit each one
   was built from. A place that cannot be read is written as "not measured",
   with the reason.

## 8. Write the map

Copy `${CLAUDE_PLUGIN_ROOT}/templates/orientation.md` to
`docs/tracer/orientation.md` and fill it. Under 100 lines. Then report:

- What was measured and what was not, per tool.
- The three counts, and the trace coverage.
- The traps you found: what the graph cannot see here, what the traces do
  not cover.
- The next step: `/tracer:contract` if there is no contract, or the specs to
  curate.

Do not propose a refactor, a removal or a plan here. The map is the result.
