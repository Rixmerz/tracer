---
name: verify
description: Independently verify a TRACER slice or an existing screen - drive its critical flows through the interface, check every CORRECT line, the component floors and the anti-pattern catalog (phase 3)
argument-hint: "[slice number, capability or URL; defaults to the slice in progress]"
disable-model-invocation: true
---

Verify "$ARGUMENTS" (if empty, the slice marked in progress in
`docs/tracer/slices.md`). Follow the `tracer` skill's rules.

You are the verifier, not the builder. Work from the specs, the audience
profile, the critical flows, `docs/tracer/floors.md`,
`docs/tracer/anti-patterns.md`, `docs/tracer/design-system.md` and
`docs/tracer/identity.md`. Do not read or
trust the builder's report. Do not fix anything: report what you find.

If the slice has no panel report in `docs/tracer/panels/` yet, you may run
`/tracer:panel` first: its findings are hypotheses that point where to look,
never a result. The flows in steps 2 and 3 are still yours to drive.

## 1. Become the audience

Read the audience profile of the capability. For the rest of this command,
judge every screen as that person would: their words, their knowledge, their
devices, their accessibility needs.

## 2. Drive the critical flows

For every critical flow the target touches, run it end to end through the
real interface (a browser driver such as rastro or Playwright, against the
deployed or production-like system):

- First prove you are on the target: the screen of the slice, signed in as
  its audience, with real data from the system (not fixtures). Evidence of
  any other screen, such as a login page, does not count.
- The success path, checking the WORKS half and every CORRECT line.
- Every failure path: trigger it and check what the person sees and how they
  recover. A failure with no clear message and no way out is a failure of
  the flow, whatever the API returned.
- Interruptions: start each long operation (an upload, a save) and navigate
  away, switch tabs or repeat it. Nothing may be lost without a warning.

## 3. Check floors and anti-patterns

- Every component on the screens meets its floor.
- Accessibility: keyboard use, focus, accessible names, contrast, target
  sizes (layout-inspector or an equivalent).
- Rendered text scanned for UUIDs, storage keys, ids, file paths and stack
  traces.
- Every entry of the anti-pattern catalog, one by one; then each family's
  principle against the screen as a whole. A case that breaks a principle
  fails even if no entry names it.
- The same action solved differently elsewhere (compare with the capability
  map).
- Consistency with `identity.md`, and with the base design system: its
  components and tokens as its documentation defines them, changed only by a
  row of the overlay in `design-system.md` (`check_overlay` on that table).
  Measure it on the render: layout-inspector's `check_design_system` on each
  screen, with the token prefixes `design-system.md` names and every overlay
  value in `extra_tokens`. A contrast failure is a finding; so is an
  off-token value with no overlay row.
- Every value, count or flag on screen comes from data the system really
  provides.
- Common actions are recognizable at a glance: icon plus label, one meaning
  per icon, no state told by color alone.
- The testing anti-patterns: the builder's last full run is clean, or its
  failures match the base list.
- The delivery anti-patterns: every claim in the builder's report is checked
  first-hand, every item asked is accounted for, and the result is reachable
  the way the audience gets it.

- Identity: `check_genericity` on each page, and every finding against
  family 14 of the catalog ("Identity, not template").
- Content: every literal line of `docs/tracer/content.md` reads exactly as
  given, and no statement of fact on screen is missing from it.
- Selectors and baselines: every selector of the slice matches an element;
  the screens of earlier slices match their baselines in
  `docs/tracer/baselines/`, at every width of the profile.
- History: the slice's publish was based on the live version, and its
  decision-log entry exists.

## When the render cannot be checked here

If this environment has no browser driver or layout-inspector, or forbids
checking the render, do not pass anything that needs the render. Either:

- verify from screenshots the person provides at each width of the profile,
  with `${CLAUDE_PLUGIN_ROOT}/templates/visual-rubric.md`, each line with the
  place on the image that decides it; or
- hand the person the verification request
  (`${CLAUDE_PLUGIN_ROOT}/templates/verification-request.md`) and give the
  verdict **built, not verified**.

## 4. Report

One table: each flow, CORRECT line, floor and anti-pattern as passed or
failed, with evidence (a screenshot, the rendered text, the step). Then the
verdict: **pass** only if every line passes.

If something fails that no spec, floor or catalog entry covered, say so: it
is an escaped expectation. Propose the CORRECT line to add to the spec and
the entry to add to `floors.md`, or to `anti-patterns.md` under the
principle it breaks.

On an existing product with no TRACER specs (a screen, a URL), derive the
audience from the user first, then run steps 2 to 4 using the templates'
floors and catalog.
