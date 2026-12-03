---
name: slice
description: Build one TRACER slice - check it is ready, implement it test-first, pass the gates and record its track (phase 3)
argument-hint: "[slice number or name; defaults to the next planned slice]"
disable-model-invocation: true
---

Build one TRACER slice: "$ARGUMENTS" (if empty, the first slice marked
planned in `docs/tracer/slices.md`). Follow the `tracer` skill's rules.

## 1. Definition of Ready

Check and report each item. If one fails, stop and say what is missing.

- Its requirements exist in the validated spec set, each with scenarios, and
  went through the empathy round.
- It lands on one capability in `docs/tracer/capabilities.md` and duplicates
  no existing one.
- Its audience, critical flows (success and failure paths, WORKS and CORRECT)
  and inherited component floors are written.
- It builds on the skeleton or earlier slices; it needs no new architecture.
  If it does, propose an ADR through `/tracer:scope` instead.
- It fits in 1 to 3 days. If not, propose a split.
- Its target is confirmed with the user: repository, screen and the exact
  destination of any external action that cannot be undone. Never copy it
  from an earlier task.
- The test environment runs: the full suite runs on the base commit, and the
  failures already there are recorded in the slice.

- On existing code, `docs/tracer/orientation.md` exists and you read it
  before any tool (if it is missing, run `/tracer:orient` first), and livespec
  `analyze_impact` ran on every symbol the slice will change: each caller
  outside the slice is named in it. If the slice changes behaviour that
  already exists, the trace of each critical flow it touches is stored as
  its characterisation.

- Its base is recorded: the commit or artifact version you read before
  building ("Based on" in the slice).
- How it will be verified is known: the browser and layout-inspector, or,
  when the environment lacks them or forbids a render check, the
  verification request the person will receive.

- **Audience gate:** for every audience whose screens it touches, an audience
  test of the current mock marked *met* in `docs/tracer/audience-tests/`, or
  a waiver signed by the outcome owner in `docs/tracer/decisions.md`. If
  neither exists, the slice is **blocked**: report it, draft the waiver for
  the person to sign if they want one, and stop. Never sign it yourself.

Mark it "in progress" in `docs/tracer/slices.md`.

## 2. Build

1. Read the audience profile, the critical flows, the floors,
   `docs/tracer/design-system.md`, `docs/tracer/identity.md` and the anti-pattern catalog before any code.
   Never fill an unspecified interface detail with the common default: if
   the specs do not say, ask or propose a spec change.
2. Turn each scenario into a test first, and each critical flow into an
   interface-driven end-to-end test that asserts its CORRECT lines; run them
   and confirm they fail.
3. Implement until they pass. Touch only what the slice's requirements need.
   Work by symbol: livespec `quick_orient` and `get_symbol_source` for the
   one symbol in hand, `search_similar` before writing a helper, and open a
   file whole only to edit it. When a test fails and the cause is not on the
   first read, run it under flowtrace and ask `trace_find_error`; do not
   follow the call chain by reading.
4. Link every new or changed symbol and test to its requirement (`@spec:`).
5. Run layout-inspector's `check_design_system` on each screen (prefixes
   and overlay values from `design-system.md`) and fix every contrast failure
   and off-token value. Run `check_genericity` on each page and answer each
   finding with its reason or remove it. Check every selector you wrote
   matches an element of the render. Self-check the screens against the anti-pattern catalog, and the tests
   against its testing anti-patterns.
6. Never change or add to the client's literal content
   (`docs/tracer/content.md`), and add no statement of fact it does not hold.
7. Anything you notice outside the slice: note it for `/tracer:scope`, do not
   build it.
8. Before publishing, pushing or saving, compare the live version with the
   "Based on" version. If someone changed it, read it, merge, and say what
   you merged. Then write the entry in `docs/tracer/decisions.md`.

## 3. Gates

Run and report each gate with its evidence:

| Gate | How |
| ---- | --- |
| Scenario tests | The slice's tests pass |
| Critical flows | Run by `/tracer:verify` (not by you): every flow passes end to end through the interface, success and failure paths, CORRECT lines included |
| Regression | One clean full run after the last change, and all earlier critical flows pass. A red counts as pre-existing only if it is on the base list; never explain it away. If the slice changes existing behaviour: `flowtrace diff` of each characterised flow against its recording, and every difference is one the slice's specs ask for |
| Spec integrity | livespec `audit_coverage`: no untraced changed code, no requirement without a scenario. Every `@spec:<id>` in the diff resolves to a spec: grep the ids (`grep -rhoE "@spec:[A-Za-z0-9._:/-]+" <source and test dirs> \| sort -u`) and compare with the spec ids from `list_specs`; an unmatched id fails, because the matcher drops it silently. For `xrepo-*` specs the slug is identical in every repository |
| Impact | livespec `git_diff_impact` on the slice's diff; explain anything unexpected |
| UI and anti-patterns | Run by `/tracer:verify`: floors, accessibility, rendered text free of ids and paths, the anti-pattern catalog |
| Static quality | delta-cube `cube_review_changes` on the slice's base (`worse` is rework, `unknown` is "not measured"), livespec's duplication baseline, and vulnerabilities and secrets within the project's limits |
| Quality floor | The contract's thresholds still hold. For any design that uses a metered service (a key-value store, a queue, email, a third-party API, database connections), its ADR has the **Limits and quotas** section (`templates/adr.md`) and the arithmetic still matches what the slice does; a missing or outdated section fails |
| Documentation | Before closing and before any release, the docs that describe the system match the diff. README, CHANGELOG, CLAUDE.md/AGENTS.md and architecture docs name what the diff added, removed or renamed (commands, routes, env vars, tools, runtimes). Every number a doc cites is re-measured by a command (tool counts, route counts, versions, coverage); a carried-over number is a failed gate. Every removed name is grepped across the docs; a hit fails the gate. The CHANGELOG has an entry. The docs and the numbers they cite are listed in `docs/tracer/orientation.md` § Documentation |
| Removal | Only when the slice removes, renames or retires a concept (an integration, a field, a feature, a brand). Search every spelling of it (snake, camel, kebab and upper case; the display label; env var names; brand variants, e.g. `manychat`, `many_chat`, `many-chat`). Each search returns zero hits in every place the product spans: every repository (backend, frontend, workers); the database (schema, enum labels, stored data such as JSON keys, custom field definitions, source/origin columns); the built output that is deployed; and production, meaning the build actually served, not the branch. Tests, migration archives and changelogs that record the removal are the only allowed hits, each listed by path with why. A place that cannot be reached is **not measured**, never passed |
| Human review | Hand the diff and the gate results to the user; wait for approval |

The removal gate's evidence is written in the slice (field `Removal` in
`templates/slice.md`): for each place, the exact command and its empty
output. The documentation gate above covers the docs; the removal gate covers
everything else, so a clean repository is not enough on its own. The trap it
exists for: the code was clean, yet the person still saw the removed
integration, because the deployed frontend was built from an older commit.

A gate whose tool is missing or could not run is reported **not measured**,
with the reason; never as passed.

If no gate that needs the render can run here, the slice is **built, not
verified**: fill `${CLAUDE_PLUGIN_ROOT}/templates/verification-request.md`
and hand it to the person with the publish. Never report it as done.

A failed gate sends the slice back to step 3 and counts as rework: note it in
`docs/tracer/slices.md`. If verification finds something no spec covered,
add the CORRECT line and the catalog entry it proposes, and count an escaped
expectation.

## 4. Close

After the user approves and the slice is deployed:

- Mark it "done" with its cycle time in days and any rework.
- Store its visual baseline: screenshots at each width of the profile in
  `docs/tracer/baselines/<slice>/`, and compare the screens of the slices it
  touched against theirs.
- Record its track: which specs and symbols changed, and why. Reindex
  (livespec `index_project`).
- Record the tool calls made before the first edit. If they passed the
  limit, or the orientation file was wrong, correct
  `docs/tracer/orientation.md` now.
- Report MEV coverage, slices remaining and the updated forecast.
