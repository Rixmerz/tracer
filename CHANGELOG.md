# Changelog

## Unreleased

## 0.26.0

- `panel`: a visual identity review apart from contrast, on every screen mode
  run (section 4b): each theme offered against each persona's age, device and
  context, the expected themes, palette, navigation pattern, icons, favicon and
  shapes; every item is a finding or "reviewed, no finding". The report has a
  table for it.
- `panel`: new missing-options review (section 4c): what the audience would
  expect and the product does not offer, each with its source; no source, no
  finding.
- `panel`: the persona's age must carry its source, and the presbyopia
  example is labelled as a general fact.
- Audience profile: new `Age and its source`, `Expected themes` and
  `Expected navigation and options` fields; no source, no claim.
- Design system: new `Themes` table (every theme offered, its expected
  audience and source). A single theme needs a reason signed by the outcome
  owner, or the panel raises a finding.
- Anti-pattern catalog, family 14: one theme by habit.

## 0.25.0

- New template `adr.md` with a **Limits and quotas** section: each metered
  resource, its plan limit, the computed usage per period with the formula and
  the margin; over 50% of a limit, what happens at the limit.
- `contract` and the `tracer` skill's ADR step require that section for any
  design using a metered service (key-value store, queue, email, third-party
  API, database connections); the Quality floor gate (`tracer` and `slice`)
  fails when it is missing or outdated.
- Anti-pattern catalog, delivery: unmetered loop against a quota.

## 0.24.0

- Panel: phone personas really run at 390 x 844 through a same-origin iframe
  wrapper (`m.html`), since resizing Chrome changes nothing; every public page
  panel has a phone persona; new first-screen measure (sticky chrome over 25%
  of the height or a hero image over 40% is a finding).

## 0.23.0

- Brand assets (favicon, app icon, share image) go through the identity
  variants and the panel like the screens; the before-publishing checklist
  checks they were chosen that way, not only that they exist.
- `panel`: new asset mode (real sizes, light and dark tab, home screen,
  link preview, 16 px enlarged, contrast against both tabs).
- `panel`: a safety or discretion finding blocks even when one persona
  raises it; personas are counted for preference, never for safety.
- Audience profile: new `Discretion` field, always asked for violence,
  health, debt, legal and similar products; it governs the icon, the saved
  name, notifications and page titles.

## 0.22.0

- New blocking section in the `tracer` skill, "Before publishing": a
  checklist per product profile (public site, platform behind login) for
  favicon, manifest, share image, sitemap, robots, llms.txt, structured
  data, canonical URL, `noindex` on previews, and the builder credit.
- Expectation contract: new fields `Built by`, `Builder credit` and
  `Product profile`. The builder asks once about the footer credit when
  working for a studio on someone else's product.
- Anti-pattern catalog, delivery: published without the basics, private
  pages made public, builder credit forgotten or imposed.

## 0.21.0

- New blocking section in the `tracer` skill, "Before the first mock is
  shown": the contract, audiences, content, empathy and design-system docs
  must exist first; delegating decisions ("you choose") removes questions,
  never steps, and makes the builder the acting outcome owner; the builder
  looks at a screenshot at every width and judges it against the style's
  rubric (layout-inspector proves no defects, not beauty); the panel runs
  and its blocks findings are fixed before anyone sees the mock; and the
  theme is chosen, never inherited from the viewer.
- `panel`: personas open a directly readable URL (local server or preview
  deploy), never a page inside a cross-origin iframe such as a claude.ai
  artifact, which they cannot read.
- `design-system`: `identity.md` states the theme and why.
- Anti-pattern catalog, family 14: origin-less colour or type, hidden face
  on a personal service, inherited theme.
- `check_genericity` refuses input that is not markup (for example an empty
  string or "see file") instead of reporting ok.

- panel: contrast was sent to layout-inspector's `check_contrast`, a tool it
  does not have (`check_contrast` is the design catalog's). It now names
  `check_design_system` for contrast on the render and `accessibility_spatial`
  for target size, the two layout-inspector tools that measure them.

## 0.20.2

- Revert 0.20.1. The step skills declare `disable-model-invocation: true`
  on purpose: `tracer` is the only skill loaded by default, and it hands off
  by reading the step's `SKILL.md` from its sibling directory, not through
  the Skill tool (test_skills.py checks this). 0.20.1 removed the flag
  without running that test. The person can still start any step as
  `/tracer:<step>`.
- The documentation gate now applies before every merge into the main
  branch, not only when a slice closes or a release is cut: no branch is
  merged without its README, CHANGELOG and CLAUDE.md/AGENTS.md updates in the
  same branch. A repository without a CHANGELOG gets one. A branch that
  changes nothing any doc describes states it in its merge evidence ("docs:
  none affected, because ...") rather than skipping the gate.

## 0.20.1

- (Reverted in 0.20.2.) Fix: every step skill (orient, design-system, migrate, contract, scope,
  retro, slice, verify, team, empathy, panel) declared
  `disable-model-invocation: true`, so the `tracer` skill, which routes to
  them, could not start any of them. The flag is removed; steps that need the
  outcome owner's sign-off still stop and ask inside the skill.

## 0.20.0

- New command and skill, `/tracer:panel` (phase 3, after a slice's mock or
  build, before the human review; the verifier may run it first). A synthetic
  user panel: personas built from `docs/tracer/audiences.md`, four to eight
  per audience, each with a card (role, age range and its design meaning,
  digital familiarity, known products, device and context, patience, goal in
  their own words, common conditions of the niche). One subagent per persona,
  in parallel; each opens its own Chrome tab on the founder's session, never
  types a password or code, is read-only on real data, copies no personal
  data and resizes to its device width (or says it could not).
- Per screen the persona thinks aloud and answers a fixed question set;
  measured items (contrast, target size of at least 24 × 24 CSS px, spacing,
  horizontal scroll, text size) are measured and the number written.
- The report, `docs/tracer/panels/<date>-<capability>.md`, counts each finding
  by the personas that hit it, with evidence and a severity; it never takes a
  vote. A finding stays a hypothesis until a real user or a measurement
  confirms it, and a basic-expectation finding goes through the learning loop.
- New templates: `panel-persona.md` and `panel-report.md`. The command is in
  the tracer router table, the README command table and the handbook.
- `/tracer:verify` may run the panel before its own flows; the report is never
  its result.
- The `tracer-design-catalog` server reports 0.20.0 too, as it did at 0.13.0,
  so every version string of the repository moves together.
- Developer mode, for an audience of developers or integrators (an API, SDK,
  CLI or library has no screens; its interface is its documentation and its
  code). The audience profile chooses the mode; a product with both runs each
  surface in its own mode. Personas: a senior backend developer under a
  deadline, a junior on a first integration, a frontend developer consuming the
  API, an AI agent calling it through MCP or the OpenAPI spec; the card adds
  stack and language, years, deadline and patience, and the tools they reach
  for. Model and effort emulate haste or thoroughness, not intelligence.
- Developer mode walks the README (time to first successful call), the
  quickstart, the OpenAPI or Swagger reference, the CHANGELOG, the error
  messages, the SDK or CLI help text, the code samples and the code, and asks
  a fixed set of questions about them (every endpoint with its examples, every
  error code documented, the auth flow end to end, a breaking change
  discoverable, comments that explain why).
- Developer mode measures instead of judging: the quickstart's commands run
  against a non-production environment when one exists (otherwise "not run"),
  the OpenAPI document goes through a validator, each documented GET is
  compared with its real response (GET only, never a write), and relative
  links are checked. Samples run in a scratch directory outside the repository.
- The report gains a `Mode` field, the walked-and-not-walked table and the
  measured table for developer mode; the persona card gains its developer
  variant. The audience profile template gains `Surface they use` (it chooses
  the mode) and `Time to first successful call` (developer audiences only).

## 0.19.0

- New gate, the eleventh: **removal**. When a slice removes, renames or
  retires a concept (an integration, a field, a feature, a brand), every
  spelling of it must return zero hits in every repository the product spans,
  the database (schema, enum labels, stored data such as JSON keys, custom
  field definitions, source/origin columns), the deployed built output and
  what production serves. Only tests, migration archives and changelogs that
  record the removal may still match, each listed by path with why. The
  evidence is the command and its empty output per place, written in the
  slice. A place that cannot be reached is "not measured", never passed.
- Rule 15 of the tracer skill, "Removal leaves zero references": a clean
  branch proves nothing about what people see. The motivating trap: the code
  was clean, but the deployed frontend was built from an older commit, so the
  removed integration was still visible.
- The release's removal gate checks the deployed build's commit against the
  release commit. `orientation.md` has a `## Removal places` section: the
  repositories, the database, the deployed build and the production address,
  each with the command that reads it.
- The migrate skill's switch-and-remove step runs the removal gate for the old
  names before the slice closes.

## 0.18.0

- New gate, the tenth: **documentation**. Before a slice closes and before any
  release, the docs that describe the system name what the diff added,
  removed or renamed (commands, routes, env vars, tools, runtimes), every
  number they cite is re-measured by a command, every removed name is
  grepped across them, and the changelog has an entry. A stale number or a
  removed name still in the docs fails the gate. It is also a step of Phase 5.
- Spec integrity resolves every `@spec:<id>` annotation: an id that matches no
  spec is dropped silently by the matcher, so it now fails the gate. A
  cross-repository `xrepo-*` spec must have the same slug in every repository.
- Phase 5 Release: each migration lists its data effects (rows deleted,
  tokens revoked, users who must reconnect), its rollback and who runs it. A
  release is done only after a live check at the deployed entrypoint passes,
  and after the step only a person can do is named and confirmed by them.
- Decisions: when the outcome owner reverses or pulls forward a recorded
  decision, its `decisions.md` entry is amended (new `Amendments` line in the
  template) instead of the change being recorded elsewhere.
- `orientation.md` has a `## Documentation` section: the repository's docs,
  the numbers each one cites and the command that re-measures each number.

## 0.17.0

- The plugin now depends on `flowtrace` and `delta-cube` as well as
  `livespec` and `layout-inspector`: installing `tracer` installs the whole
  reference toolchain. Both must be listed in the same marketplace.
- The entry skill points at delta-cube's own skill.

## 0.16.0

- One entry point: `tracer` is now the only skill loaded by default. It
  carries a table from the situation to the step (`contract`, `orient`,
  `empathy`, `design-system`, `slice`, `verify`, `scope`, `migrate`, `team`,
  `retro`) and the agent reads that step's file only when the situation calls
  for it. `orient` and `migrate` no longer load their descriptions into every
  session; their triggers moved into `tracer`'s. Every step still starts
  directly as `/tracer:<step>`.
- Fifth and sixth trials (Django 5.1.4 and a Spring application): `orient`
  maps a large repository one capability at a time (scoped hotspots, a trace
  of that capability's tests only, scoped coverage); `migrate` gains notes
  for compiled languages (driver in the test tree, a forked test process, a
  generated mock class name), for an entry-point control that comes out
  equal, for callers behind a re-export, a third run when an order differed,
  and `FLOWTRACE_SAFE_REPR=1` for a test that fails only when traced. The
  evidence adaptation records both trials and names KernoDB in the decision
  not to add a memory store.

- `/tracer:migrate` after a fourth trial: the ignore file's shape is shown, the dead-code list is known to hide spec-linked symbols, the driver may remain the old code's last caller, and coverage is restored by re-tracing the suite at the end of the slice.
- Third trial findings (a JavaScript command-line tool), in `orient`,
  `migrate` and the evidence adaptation: migrate always characterises one
  level above the rule (caller, entry point or driver), runs the negative
  control at the driver and repeats it through a real entry point after the
  switch, and accepts `find_dead_code(include_public=True)` or `quick_orient`
  as proof the old code is unused; orient lists subcommands from where they
  are registered, treats a function passed to a registration call like a
  decorated one, says `new X` may read "not seen", requires generated and
  vendored code out of the index before reading coverage, and names `project`
  as a name or an absolute path.

- Second trial findings, in `orient`, `migrate` and the evidence adaptation:
  coverage is `symbols_with_hits_non_test` over `symbols_non_test`;
  `find_dead_code(path=)` is named, with the fallback for a livespec that
  lacks it; migrate removes the traces recorded before the switch before it
  checks that the old code is "not seen" (a `rescued` entry marked
  `stale_evidence` is that case); a "worse" from `cube_review_changes` on a
  file that only gained an import or a call is recorded, not fixed; driver
  scripts are kept with the characterisation files and named in the slice.

## 0.15.0

- Evidence adaptation (`docs/adaptations/evidence.md`): how an agent comes
  to know existing code and what proves each claim about it. Three kinds of
  evidence with one reference tool each (livespec for what is written,
  flowtrace for what ran, delta-cube for the shape it is in), eight rules
  for spending as little context as possible, and a table of which tool to
  call at which moment of a slice.
- New command `/tracer:orient` and template `orientation.md`: the map of an
  existing repository, written from tool results and read before any tool.
- Existing code now has four steps before the slice plan: orient,
  characterise, specify, slice. Unused code is sorted into executed, not
  seen and no evidence, and nothing is removed on static evidence alone.
- Slice gates name their tooling: the regression gate compares a
  characterised flow before and after when a slice changes existing
  behaviour, and the static-quality gate asks delta-cube whether the touched
  files are worse. A gate whose tool is missing reports "not measured".
- Each closed slice records the tool calls made before its first edit.
- New command `/tracer:migrate`: a rule moves from old code to new in a
  slice of its own. Its behaviour is recorded as a trace before it is
  touched, the new code is compared against the recording, and the old code
  is removed in the same slice. A difference is a regression, a volatile
  value, or a bug in the old code that the outcome owner decides on.
- `/tracer:orient` also records the tables the code touches and its largest
  groups of copied code.
- First trial of orient and migrate on a Flask app, fixes: orient reads
  trace coverage (symbols with hits over symbols in non-test code) next to
  how many events resolved, and names the entry points no trace exercised;
  counts first, then names with a small `limit`; the three counts are not a
  partition; a not-seen symbol a framework registers is not a removal
  candidate. Migrate builds the caller list from static and runtime
  evidence, may read the one symbol being migrated, characterises state
  changes through a driver at the boundary, requires a negative control,
  repeats the comparison through the real callers after the switch, never
  regenerates characterisation traces, and keeps a rule list in the
  orientation. Tool parameters are given once. The evidence adaptation adds
  the trial's measured cost.

## 0.14.0

- Sponsor and audience are distinct (method 9.7): the contract names the
  sponsor and three to five audience representatives per audience.
- Audience tests before code: on sketches before the identity is fixed and
  on the mock before sign-off, with an exit criterion (critical flows done
  without help by 4/5). The sponsor's approval alone no longer validates a
  mock. The audience decides usability; the sponsor decides rules, content
  and brand; the outcome owner settles conflicts in the decision log.
- Presentation kept replaceable in the skeleton (tokens, overlay, no business
  rules in components) so late feedback costs less.
- Audience gate (blocking): no production interface code for an audience
  without an audience test marked *met* or a waiver signed by the outcome
  owner in the decision log; blank contract fields block phase 0 the same
  way. Enforced in `tracer`, `slice` and `contract` skills; waiver format in
  `decision-log.md`.
- Example 6 in the examples book: the audience gate.
- New template `audience-test.md`; roles, cadence, edge cases and FAQ updated.

## 0.13.0

- Examples book (`docs/examples/`): a one-page professional site in light
  mode, a product slice with its gates and an escaped expectation, a team
  sprint with the real output of `team_assign` and `team_balance`, a
  retrospective, and a scope change.
- `team_assign` ends every relay at the LT and flags a relay gap when fewer
  than two other people may hold a card.
- Every template and test is in English.

## 0.12.0

- Teams adaptation (`docs/adaptations/teams.md`): every card carries
  complexity and responsibility (a rubric, highest factor wins); repository
  profiles add a complexity multiplier and a responsibility floor; card types
  (execution, diagnosis, analysis, exploration), with analysis timeboxed into
  a spec; dynamic capacity from expertise per repository and speed per type;
  responsibility capped by role and by repository expertise, with a
  co-holder above the ceiling; cells of three with a relay A → B → C → LT
  that never returns to A; evidence-based progress checks placed by
  responsibility; a protected free margin of 20 to 25 %; capped pay for
  absorbed load; technical leads' load; cross-team pull requests reviewed in
  the margin; worst-case velocity and a speed / cruise / balance mode with
  hysteresis and a bus-factor floor; metrics, parameters and risks.
- Templates in `plugin/templates/team/`: card, responsibility rubric,
  repository profile, person, assignment procedure, balance report.
- `team_assign` and `team_balance` in the catalog server (`plugin/mcp/team.py`).
- `/tracer:team`.

## 0.11.0

From the retrospective of a one-page site built without the toolchain (#5).

- Anti-pattern catalog: a new family, **Identity, not template** (eyebrow
  labels, middle-dot metadata, decorative monospace, big number with small
  label, one word in color, numbering without a sequence, entrance effects
  everywhere, endless motion, hover on every card, arrows in buttons,
  template palette, one card style, ornaments sized apart from what they
  frame); orphans in a grid and dead title columns under composition; client
  words rewritten and facts nobody provided under trust; publishing over an
  unread version, "not verified" reported as done and history with no
  reasons under delivery; selectors that match nothing and no visual
  baseline under testing.
- `check_genericity` in the design catalog server: counts those traits in a
  page's HTML and CSS.
- The client's content is a requirement: `client-content.md` inventories it
  as literal or free, each literal line is a scenario, and the builder adds
  no fact the client did not give.
- Verification without the toolchain: a slice that cannot be checked on its
  render is "built, not verified" and hands the person a verification request
  (390, 768 and 1440 px, the critical flow, the literal content, contrast);
  `visual-rubric.md` for a separate verifier reading screenshots.
- Audience profiles and the empathy round are a gate before the first mock,
  with a light mode for small products; profiles name urgency and what the
  person looks for in five seconds.
- Decision log (`decisions.md`): one entry per slice, publish or version, with
  the version it was based on; publishing checks the live version first.
- Visual baselines per closed slice, compared by the next one.
- Handbook: the client's content (8.4.1), decisions and versions (16), an
  institutional-site profile and environments without the plugin (22), new
  edge cases.
- `/tracer:retro`: a retrospective from the decision log and the history,
  marked fact, inference or hypothesis, whose lessons feed the floors and the
  catalog.
- The editorial style fits law firms, professional services and institutional
  sites, so a brand look comes from the catalog instead of being invented.

## 0.10.2

- Every skill names itself (`name`, as the Agent Skills spec requires; six of seven had none), and
  `plugin/mcp/test_skills.py` checks each skill's frontmatter against the spec as anthropics/skills'
  validator does: allowed keys, a kebab-case name equal to its folder, a description of at most
  1024 characters with no angle brackets, YAML a strict parser reads, under 500 lines.

## 0.10.1

- layout-inspector is a dependency of the plugin: the slice and verify steps
  call its `check_design_system`, so installing tracer installs it.
- Fixed a broken sentence in `/tracer:design-system` step 5.

## 0.10.0

- Each design system in the catalog says what a brand may adjust and what
  stays fixed (`limits`); `check_overlay` refuses a row that changes a fixed
  part, and any row for a system used as published (GOV.UK, Polaris).
- The CSS token prefixes of each system (`css_tokens`), read from its own
  package files, so the render can be checked against it.
- The slice and verify steps measure each screen with layout-inspector's
  `check_design_system`: values outside the system's tokens and the
  overlay, and text contrast on the real render.

## 0.9.0

- Design catalog: documented design systems by category, with their owners,
  documentation, packages and licenses (read from the npm registry), and
  visual styles by family, each with its accessibility risks and the systems
  that carry it.
- `tracer-design-catalog`, an MCP server in the plugin (standard library
  Python): ranks systems and styles for a context, writes the starting
  `docs/tracer/design-system.md`, checks a brand overlay against its base and
  checks WCAG contrast.
- `/tracer:design-system`: the product is built on a documented design
  system; a style or a company's brand is an overlay of only what it
  changes, never an invented system. The contract, slice and verify steps
  read `design-system.md`.
- Four anti-patterns under consistency and identity: invented design system,
  overlay over the rules, a style taken for a system and a rebuilt base
  component.

## 0.8.0

- New list, delivery anti-patterns, checked by the verifier before reading a
  builder's report: hearsay as fact, someone else's work as one's own, done
  but not reachable, half the request reported as whole, spec read in part,
  context copied instead of checked, irreversible write with unchecked
  fields, one-environment architecture, inputs the contract does not list
  and silent end.
- Seven testing anti-patterns: baseline from the wrong commit, testing
  another build, tests that collide, a guard skipped instead of fixed, checks
  that change the person's state, a gate run differently and trace links
  that do not resolve.
- Two interface anti-patterns: choices the audience cannot make (effort) and
  unknown origin (trust and honesty).

## 0.7.0

- New anti-pattern family, composition and space: the screen gives space in
  proportion to the work. Ten entries: space against the task, columns by
  count instead of need, reserved space for nothing, side by side too narrow,
  embedded viewer too small, wide content in a narrow box, nested scroll
  traps, fixed proportions only, actions far from their content and no
  hierarchy.

## 0.6.0

- The anti-pattern catalog is organized by the principle each entry breaks,
  in twelve families: attention and place, the audience's language, effort,
  feedback and state, safety and recovery, orientation and navigation,
  consistency and identity, access, recognition, trust and honesty,
  permissions and visibility, and perceived speed. A screen is checked
  against each principle, not only the listed entries, and a new case is
  filed under the principle it breaks.
- 65 new interface anti-patterns (81 in all), among them lost place, focus
  dropped, feedback far from its cause, codes instead of names, formats of
  the machine, asking twice, progress that does not progress, success before
  it happened, work lost on error, dead ends, off-system look, numbers that
  do not add up, machine output as fact and hidden is not forbidden.
- Six new testing anti-patterns: tested as the wrong person, presence
  instead of meaning, one size only, perfect data only, tests bound to the
  clock and dependencies that never fail.
- The verifier checks every principle on the screen as a whole; the empathy
  round asks what would make the audience doubt what they see.

## 0.5.1

- The two anti-patterns added in 0.5.0 are generalized: changes out of sight
  (any action that changes data must bring the user to where the change
  happened, without a full page reload) and information the audience cannot
  read (no information, or access to it, in a type or form the audience does
  not understand).

## 0.5.0

- New principle: mock first, then straight to the MEV. The interface is built
  as a mock with every detail the client expects and validated by the outcome
  owner before production code; there is no proof of concept and no MVP.
  Phase 1 gains the mock step and its sign-off.
- Anti-pattern catalog: new item out of sight (adding a row does not bring
  it into view), raw formats for a non-technical audience (a JSON tab for
  human resources).
- Empathy round asks what the audience must never see and whether a new item
  lands in view.
- The rule against temporary architecture says stub, not mock, for a fake
  integration.

## 0.4.0

- Anti-pattern catalog: words where a picture reads faster, state shown only
  by color, interfaces built on data nobody provides, work lost by moving on.
- New testing anti-patterns list: reds explained away, done without a clean
  full run, evidence of the wrong target, fixtures that hide the contract,
  tests that leak the machine, happy path only, claims from reading code,
  broken test setup.
- Component floors: buttons and actions (icon plus label, one meaning per
  icon, no color-only state); uploads survive navigation.
- Definition of Ready: confirmed target and a running test environment with
  base failures recorded. Definition of Done: one clean full run.
- Verifier: evidence must show the target screen, signed in, on real data;
  interruption checks.
- Empathy round: asks what the audience recognizes faster as a picture.

## 0.3.0

- Templates ship inside the plugin; empathy round, critical flows and the
  UI/UX anti-pattern catalog.
