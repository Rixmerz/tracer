# Adaptation: evidence, existing code and the context budget

TRACER says what to build and when it is done. It does not say how an agent
comes to know the code it works on, what proves each claim it makes about
that code, or what that knowledge costs. On a small new product the gap does
not show. On existing code it decides everything: an agent that learns a
repository by reading files spends its context before it writes a line, and
an agent that reasons from source alone states things the program does not
do.

This adaptation answers that. It keeps the ten principles and plugs into
TRACER at the same two points as every adaptation: the unit of work is the
slice, and the moment to change the rules is the end of a slice.

## 1. The problem

- The agent reads whole files to answer questions a query answers in one
  line. Its context fills with code it never needed.
- Each session relearns the repository from zero. What the last session
  understood is gone.
- Static reading misses what only happens at run time: dynamic dispatch,
  dependency injection, reflection, registries. Code is reported dead that
  runs every day, and code is kept that nothing has run in years.
- A slice passes its tests and leaves the files it touched in worse shape,
  and nobody measured it.
- Having good tools does not help. Without a rule that says which one to
  call at which moment, the agent calls none, or all of them.

## 2. Three kinds of evidence, one owner each

Every claim about code rests on one of three kinds of evidence. Each kind
has one tool that owns it. They are not merged, and none of them is asked
for what another one owns.

| A claim about | Evidence | Reference tool | Typical question |
| --- | --- | --- | --- |
| What is written | Static: symbols, calls, specs, links | [livespec](https://github.com/Rixmerz/livespec) | Who calls this? What breaks if it changes? Which requirement does it implement? |
| What ran | Run time: one span per call, with arguments, results and errors | [flowtrace](https://github.com/Rixmerz/flowtrace-debugger) | Did this run? In what order? Where did it fail? Does it behave as before? |
| What shape it is in | Structure: centrality, debt, smells, tensions per file | [delta-cube](https://github.com/Rixmerz/delta-cube) | Where do I look first? Did this change make the file worse? |

livespec is the hub: it holds the graph and the chain from requirement to
code to test. Run-time evidence is poured into that graph
(`ingest_traces`), so one question to livespec is answered with both. The
structural verdict stays in delta-cube and is asked for twice per slice, no
more (section 5).

A team may replace any of the three. What it may not do is make a claim of
one kind from evidence of another: "this is dead" from static reading
alone, "this works" from reading the code, "this is clean" from green
tests.

## 3. The rules

1. **The cheapest evidence that can prove it.** A written note costs
   nothing, a query costs a line, a trace costs a run, reading a file costs
   the file. Go up only when the step below cannot answer.
2. **Ask by symbol, never by file.** Orient on the symbol
   (`quick_orient`), ask who calls it and what it reaches, and read only
   that symbol's source (`get_symbol_source`). A file is opened whole only
   to edit it.
3. **Run before reasoning.** When behaviour is in doubt (a bug, a call the
   graph does not show, an order of operations), capture a trace and query
   it. Following a call chain by reading costs more and proves less.
4. **Query the trace, never paste it.** A trace is read through its tools
   (`trace_tree`, `trace_find_error`, `log_aggregate`, `flowtrace diff`), which
   return the part that answers. The file itself never enters the context.
5. **Counts first, lists on demand.** Every query that can return a long
   list is asked for its summary first (`summary_only`, a small `limit`).
   A list is fetched only when the count says it is worth it.
6. **What was learned is written down.** The map of the repository lives
   in `docs/tracer/orientation.md` and is read before any tool is called.
   A session that learns something the map lacks adds it before it ends.
7. **A stale index is a wrong answer.** After editing, reindex what
   changed before asking again. Run-time evidence for a function that was
   edited is gone, and that is correct: it described the old body.
8. **Not measured is said, never hidden.** When a tool is missing or
   cannot run, the gate it feeds reports "not measured" with the reason.
   It is never reported as passed. This is rule 12 of the method applied
   to code evidence.

## 4. The orientation file

`docs/tracer/orientation.md` (template `orientation.md`) is the one place
an agent reads to know a repository, in under a hundred lines:

- What the system is and how it is run and tested, as exact commands.
- Its entry points: endpoints, commands, jobs.
- The ten files that matter most and the state each is in.
- Where each capability lives: its main symbols, not its files.
- What is known to be dead, what is known to run, and what nobody has
  evidence for.
- The traps: what the static graph cannot see here, what the traces do not
  cover, what must not be touched and why.
- The date and the commit it describes.

It is written once by `/tracer:orient` and corrected at the close of any
slice that found it wrong. It is not documentation for people and it does
not describe the code line by line: a line that a query answers does not
belong in it.

## 5. Which tool at which moment

The gates of the method stay as they are. This table fixes their tooling
and adds the moments before the gates.

| Moment | Call | It answers | Stop when |
| --- | --- | --- | --- |
| Start of any session | Read `orientation.md` | Where things are | Always; no tool before it |
| First contact with a repository | `/tracer:orient` (section 6) | The map | The file is written |
| Slice ready check | livespec `analyze_impact` on each symbol the slice will change | What else moves | Every caller outside the slice is named in the slice |
| Before writing a helper | livespec `search_similar` | Whether it already exists | A match: extend it. None: write it |
| Building | livespec `quick_orient`, `get_symbol_source` | The one symbol in hand | The scenario test passes |
| A test fails and the cause is not on the first read | Run it under flowtrace, then `trace_find_error` | The failing call, its arguments and its callers | The cause is named |
| The graph shows no caller for something plainly in use | Run the flow under flowtrace, livespec `ingest_traces` | The dynamic caller | `who_calls` shows it |
| Before changing code that persists data | livespec `find_data_access` on the table or the symbol | Who reads and writes it | Every other writer is named in the slice |
| A file or a function shows up more than once while orienting | livespec `find_clone_clusters` | Whether it is one of several copies | Read the representative and the differences, not each copy |
| Gate: regression, on a slice that changes existing behaviour | `flowtrace diff` of each characterised flow, before against after | What behaves differently: calls, arguments, results, errors | Every difference is one the slice's specs ask for |
| Gate: spec integrity | livespec `audit_coverage` | Untraced code, requirements without scenarios | None |
| Gate: impact | livespec `git_diff_impact` | What the diff touches | Anything unexpected is explained |
| Gate: static quality | delta-cube `cube_review_changes` on the slice's base, and livespec's duplication baseline | Whether the touched files are worse | Verdict `ok`; `worse` is rework; `unknown` is "not measured" |
| Close | livespec `index_project`, `record_track`; correct `orientation.md` if it was wrong | History and a current map | The map matches what was learned |

Two rules about the order. The impact check comes before the first edit,
not only at the gate: finding a caller after the code is written is rework.
And the structural check runs on the slice's whole diff once, at the gate,
not after each edit.

## 6. Existing code: orient, characterise, specify, slice

The method's answer for work that starts on existing code is to
reverse-engineer the specs first. This is how, in four steps, each one
finished before the next.

**Orient** (`/tracer:orient`). Index the repository, take its overview and
its hotspots, list its entry points, and write the orientation file. No
source is read in this step beyond what a query returns.

**Characterise.** Run what the system already has that exercises it (its
test suite, its critical flows by hand or by a driver) under flowtrace, and
ingest the traces. From here the graph holds what ran, and three things
become true statements:

| Tier | Meaning | What may be done |
| --- | --- | --- |
| Executed | The traces contain it | It is in use. Never a removal candidate |
| Not seen | The traces reached its file and it did not run, and nothing calls it | A removal candidate, in a slice of its own, with a spec change. Only as strong as the flows traced: never propose removal of a symbol whose entry point no trace exercised, or that a framework registers by decorator |
| No evidence | No trace reached its file | Nothing. Get a trace that covers it first |

Keep one trace per critical flow as its characterisation: the recorded
behaviour that a later slice must not change by accident.

**Specify.** Propose specs from the code (`propose_specs_from_codebase`),
curate them with the outcome owner, and link them. Only the capabilities
the MEV touches are specified in full; the rest keep their proposed specs
as they are. The MEV is then written as a delta on top.

**Slice.** From here it is TRACER as written. A slice that changes
existing behaviour compares its critical flows against their
characterisation at the regression gate.

**Migrating** a rule to new code is a slice with one more obligation
(`/tracer:migrate`): the old code's recorded behaviour is the
specification. The rule is traced before it is touched, and two runs of the
old code must match each other before the recording counts. The new code
links to the same requirement as the old, is held to the recording at the
boundary the rule is called from, and the old code leaves in the slice
that proves the new one equal. A difference is a regression, a volatile
value with its reason written down, or a bug in the old code that the
outcome owner decides on; the agent never decides that alone. A migration
is finished when every migrated rule is implemented by new code with a
test and no trace reaches the old.

## 7. Parameters

| Parameter | Default | Change it when |
| --- | --- | --- |
| Orientation file | Under 100 lines | Never longer; split by capability instead |
| Calls before the first edit of a slice | 12 | A repository whose map is still young |
| Characterisation | One trace per critical flow | Regulated domains keep one per failure path too |
| Removal | "Not seen" only | Never on static evidence alone |

When a slice needs more calls than the limit before its first edit, the map
is what failed. The close of that slice adds what was missing, as the
learning loop adds a floor when an expectation escapes.

The first full trial of orient and migrate, on a 138-symbol Flask app, took
25 tool calls to orient and about 110 to migrate one rule. About 75 of those
were trace runs and comparisons across six inputs, a negative control and a
mutation control. The agent opened three source files in part and ended with
every comparison equal and the suite green. It also found eighteen defects in
the method and tools, which this revision and the tools' next versions
address. A second trial, on the same app with another rule and after that
revision, found 12 of the 18 earlier defects gone, 2 partly and 4 still
there (two by design: the state directory inside the project, now
git-ignored, and callers through a proxy, which only a trace shows), and six
new, smaller ones, addressed in this revision. Orient took 43 calls and
migrate 137, 95 of them trace runs and comparisons over ten inputs, and no
source file was opened whole. A third trial, on a JavaScript command-line
tool, completed both procedures with every comparison equal and both controls
different; 94-96% of the trace events in the flows resolved to symbols. Orient
took 34 calls and migrate 169, 120 of them trace runs and comparisons over ten
inputs. It found that construction with `new` left no edge, that unused exports
were never listed as dead, and that vendored bundles made up nine tenths of
the index, all addressed in the tools' next revision. A fifth trial moved one
rule inside Django 5.1.4 (2,832 files, 39,763 symbols), oriented on one
capability. The index took 62 s and reindexing 4 s. Tracing two test labels
ran 55 times slower than untraced (98 s against 1.8 s) and wrote 1.4 GB; all
1.7 million calls resolved to symbols in 23 s. Orient took 44 calls and
migrate 168, no source file was opened whole, eight inputs compared equal and
both controls came out different. What it changed: on a large repository the
map is made per capability, the trace is of that capability's tests and never
of the whole suite, and callers through a re-export need a text search until
the index follows them. A sixth trial, on a Spring application in Java,
completed both procedures (orient 28 calls, migrate 71) with 94.7% of trace
events resolved. It found that a build tool that forks its test process left
the tracer behind, that calls on a typed receiver were not bound to the
receiver's class (a method with two callers showed none), and that the
negative control through the real entry point came out equal, so that proof
rested on the driver alone. Six trials are not a benchmark.

Each closed slice records, beside its cycle time and rework, the number of
tool calls before its first edit. It is the one number that says whether
the map is working.

**What was measured, and what it changes.** Two sessions answered the same
six questions about a 70-file library, one by searching and reading files
and one through the index. Both were right every time. The second read 31%
fewer characters and spent 28% fewer input tokens, and nearly all of that
came from taking 8 turns in place of 11: every turn sends the whole session
again, which outweighs anything a tool returns. So the unit to save is the
turn. Ask the questions that do not depend on each other in the same turn,
and prefer the one query that answers over three that approach it. On a
small repository whose questions name what they are about, expect a modest
gain.

On a large one (Django, 2,898 files, eight questions, two sessions each way)
the index sessions were right every time in 16 and 17 turns; the file
sessions took 19 and 35, and one of them named a caller that does not exist.
But both index sessions had to finish the "who calls this" questions with a
text search, because the graph missed calls made through `super()` and on
subclasses. That was fixed afterwards, and one case stays open: a call on a
value whose class the code does not show is found by name or not at all. So
a caller list from the graph is a floor, not a total. Before a change that
depends on having every caller, of a method that is overridden or called
through attributes, confirm the list with one text search for the method's
name.

## 8. What is not in the toolchain, and why

- **A separate memory store (KernoDB was the candidate).** The map, the decisions and the specs are
  files in the repository: versioned with the code they describe, readable
  by a person, present in every session with no setup. A database for the
  same content adds a second copy that can disagree with the first. This
  is revisited only if evidence has to be shared across repositories that
  cannot share files. KernoDB's versioned units and integrity checks solve
  a problem this flow does not have: git already versions these files, and
  each tool already keeps its own index, which is rebuilt, not preserved.
- **One tool for all three kinds of evidence.** The three change at
  different speeds and fail in different ways: a graph is rebuilt on every
  edit, a trace is true only for the run that made it, a structural score
  moves slowly. Joined in one index, the slowest sets the freshness of all.
  They meet in the answers, not in the storage.
- **Summaries written by a model.** They cost on every change and can be
  wrong without a test saying so. The orientation file is written from
  query results and corrected by slices; nothing in it is generated prose
  about code nobody ran.

## 9. Compatibility with TRACER

The question was whether this needed to be a separate method. It does not.
TRACER already separates what is fixed (ten principles, eleven gates) from
what a context may add (an adaptation), and everything here is an addition.
Checked rule by rule, as section 22 of the handbook asks:

| Principle | What this adaptation does to it |
| --- | --- |
| 1. Design for the destination | Untouched. Orientation describes what exists; the ADRs still decide where it goes |
| 2. No throwaway code | Reinforced. The map and the characterisations are kept in the repository and corrected by later slices; nothing is built to be discarded |
| 3. Spec before code | Reinforced for existing code: specs are proposed from the code and accepted by the outcome owner before the first slice, and a migration treats recorded behaviour as the spec |
| 4. Every slice is deployable | Untouched |
| 5. Every slice passes the gates | The gates stay, and the removal gate is added to them (eleven now). Three get their tooling fixed (regression, impact, static quality). "Not measured" is a new status of a gate, never a pass |
| 6. All code is traced | Extended, not changed: a removal needs run-time evidence, and the old and new code of a migration link to one requirement |
| 7. Scope is filtered by the expected value | Used as is. A removal candidate and a behaviour the client wants different both go through `/tracer:scope` |
| 8. See the product from the client's side | Untouched. This adaptation is about code, and adds nothing to the audience profile or the empathy round |
| 9. Done means correct, not just working | Untouched for the interface. For code it adds that "the same as before" is proved by comparing behaviour, not by reading |
| 10. Mock first, then straight to the MEV | Untouched. Orientation and characterisation are not a prototype: they produce no product code |

Two places where it presses on the method, stated so nobody finds them
later:

- **It adds work before the first slice** on existing code: orient,
  characterise, specify. That time belongs to phase 1 and comes out of its
  share (10 to 20% of the MEV by default); on a large legacy system raise
  the share rather than skip a step.
- **It names tools.** The method says a team chooses its own tools for each
  gate. The three named here are the reference toolchain, as livespec
  already was; section 11 says what holds without them.

What would have required a separate method, and was not needed: a different
unit of work, a different definition of done, or a rule that contradicts a
principle. None of the rules above does.

## 10. Vocabulary

| Here | In TRACER |
| --- | --- |
| Evidence | What a gate accepts as proof |
| Orientation | The part of phase 1 that existing code adds |
| Characterisation | A critical flow recorded before the slice that may change it |
| Tier | The state of a symbol for the scope filter: only "not seen" can be proposed for removal |
| Not measured | "Built, not verified", for a code gate |

## 11. Without the tools

The rules hold with any toolchain, and with none. An agent with no index
keeps the orientation file by hand and reads by search before it reads by
file. With no tracer, behaviour in doubt is settled by running the test and
printing, and the regression gate says its characterisation was not
measured. With no structural tool, the static-quality gate reports what the
linters say and names what it did not check. What is never done is to
report a gate as passed on evidence that was not taken.
