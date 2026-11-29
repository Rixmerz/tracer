---
name: panel
description: Run a synthetic user panel on the real interface before real-user testing - personas built from the audience profiles navigate it read-only in Chrome, think aloud, answer a fixed question set and measure, and the report counts each finding by persona - a pre-filter that never replaces real users
argument-hint: "[capability name or URL; defaults to the slice in progress]"
disable-model-invocation: true
---

Run the panel on "$ARGUMENTS" (if empty, the slice marked in progress in
`docs/tracer/slices.md`, or the slice just built). Follow the `tracer` skill's
rules. No production code is written and no real data is changed.

Read first: `docs/tracer/audiences.md`, `docs/tracer/contract.md`,
`docs/tracer/floors.md`, `docs/tracer/anti-patterns.md` and the capability's
flows in `docs/tracer/flows/`. If there is no audience profile, stop and run
the profile step of `/tracer:contract` first.

## What the panel is, and is not

The panel is a pre-filter. It clears the obvious problems (a control that does
not read as a control, text too small, a destructive action with no
confirmation, jargon on the first screen) before the real users of a round
(three to five per audience) are given the product, so their time goes to what
only a person can find.

- **It never replaces real users.** The audience test and the verifier's flows
  still run with real people, on real flows.
- **A finding from it is a hypothesis** until a real user or a measurement
  confirms it.
- **Synthetic personas share the model's biases.** So the report counts how
  many personas hit each finding and with what evidence. It never reports a
  vote, a majority or a score.
- **A panel run never counts** toward the audience gate or a waiver in
  `decisions.md`.

## 1. Build the personas

From `docs/tracer/audiences.md`, for each audience of the screens under test,
write four to eight personas. Fewer than four loses the spread of ways of
reading a screen; more than eight adds cards without adding a reading.

Each card (template `${CLAUDE_PLUGIN_ROOT}/templates/panel-persona.md`) has every
field:

- **Role** in the audience's work (partner, associate, the assistant who runs it daily).
- **Age range and how it relates to design.** Presbyopia after about 45 means
  larger text and more contrast; the card says what it means for this product.
- **Digital familiarity**, in concrete terms (uses banking apps daily; uses
  email only on the phone).
- **Products they already use**, and the expectations those teach them.
- **Device and context**: a desk, a phone on the move, a shared screen, one hand.
- **Patience and time**: how long they search before leaving, and how urgent the visit is.
- **Goal, in their own words**, not the product's.
- **Common conditions of the niche population**: presbyopia, colour vision
  deficiency (about 1 in 12 men), a small screen, low bandwidth. Common, not
  extreme: no blind persona unless the profile names one.

Write them as people, never caricatures: one trait that matters for the screens
is enough. For a law firm app: a partner, about 58, on desktop, reads with
reading glasses and wants bigger text; an associate, about 32, mostly on the
phone between hearings; an assistant, about 45, who runs the app every day and
knows its shortcuts.

## 2. Model and effort per persona

The model and effort emulate how a person reads (thoroughness and haste), not
how intelligent or how old they are. Age, knowledge and goals come only from the
written profile, never from the model.

- **Skimmer:** a smaller model with a short run. Reads headings, the primary
  action and the first screen, then moves on.
- **Meticulous reader:** a larger model with the longest run. Reads every label
  and measures every control it is asked to measure.

Set the model on each Agent call. Reasoning effort is not a parameter this
skill can rely on: where the Agent tool offers no effort setting, effort is set
in the brief instead, as three numbers written on the card: how many screens the
persona must reach, how many measured items it takes, and how long its
think-aloud is allowed to run. Either way, the card records the reading depth
(skimmer or meticulous) and the model used.

## 3. Run the panel

Use the Agent tool: one subagent per persona, all in parallel, each given only
its own persona card and the list of screens. Each subagent works in Chrome
(Claude in Chrome) and follows these rules:

1. Calls `tabs_context_mcp` first, then opens **its own new tab**. It never
   reuses the founder's tab.
2. Uses the founder's existing session. **It never types a password or a
   code.** If a screen asks for either, it stops there and records
   "not measured: sign-in needed".
3. **Strictly read-only on real data.** It does not save, send, delete,
   publish or submit, and it opens no dialogs and confirms none. The
   destructive-action question is judged from the control's label, placement
   and attributes, never by activating it.
4. **Copies no personal data.** It may say that a field exists, never what it holds.
5. **Resizes to its device width** (phone about 390 px, tablet about 768 px,
   desktop about 1440 px). If resizing has no effect, it writes "width not
   measured" and does not claim the screen was checked at that width.

## 4. Per screen: think aloud, then the questions

For every screen on its path, the persona writes a think-aloud in its own
voice:

- What I think this is.
- What I expect a click to do.
- Where I got stuck.
- What word I expected instead of the one on the screen.

Then it answers the fixed question set, each answer with a yes or no, or a
number, and the place on the screen:

1. What here is clickable, and what is not?
2. Are the controls too close together, or too small?
3. Can I read it: contrast, text size?
4. Is each word mine, or is it jargon or another language?
5. If I make a mistake here, is the destructive action distinct, and is it confirmed?
6. Where is help?
7. What is this screen for me, and would I use it? (the value question)

**Measured items are measured, never judged by eye, and the number is written:**

- **Contrast ratio:** layout-inspector `check_contrast`, or the colours from
  `getComputedStyle`. Thresholds: 4.5:1 for text, 3:1 for large text and controls (WCAG 2.2 AA).
- **Target size:** `getBoundingClientRect` on each control. Threshold: at least
  24 × 24 CSS px (WCAG 2.2 AA, 2.5.8).
- **Spacing:** the gap between neighbouring targets, from `getBoundingClientRect`.
- **Horizontal scroll:** `document.documentElement.scrollWidth` against
  `clientWidth`. Any excess is a finding.
- **Text size:** the computed `font-size` from `getComputedStyle`.

The javascript_tool only reads the page. A script that changes it is not a measurement.

## 5. Report

Write `docs/tracer/panels/<date>-<capability>.md` (template
`${CLAUDE_PLUGIN_ROOT}/templates/panel-report.md`):

- The persona cards, as run.
- Each screen reached, at which width, and each screen not reached, with why.
- One merged findings table: finding, screen path, personas who hit it (the
  count and which), evidence (a measure, or a quote from the think-aloud),
  severity, and the CORRECT line it breaks, if any.

Severity: **blocks** means the persona cannot finish the flow; **confuses**
means it finishes but is wrong about what happened or what the screen is for;
**polish** means no effect on finishing or understanding.

A finding raised by several personas appears once, with its count. The count is
shown, never turned into a verdict. A finding raised by one persona stays in
the table: a single persona is neither dropped nor promoted. A finding backed
by a measurement is confirmed by that measurement; it is not confirmed by how
many personas raised it.

## 6. What happens to the findings

- A finding that breaks a **basic expectation** (the audience would feel the
  product is broken) goes through the learning loop: the missing CORRECT line
  is added to its spec, and the cause to `floors.md`, or to
  `anti-patterns.md` under the principle it breaks. If the slice was marked
  done, it is reopened as rework.
- Every other finding goes to the slice's rework list or to the next round's
  test, marked as a hypothesis until a real user or a measurement confirms it.
- The report is an input to `/tracer:verify`, never its result. The verifier
  still drives the critical flows itself.

## Where it fits

After a slice's mock or build, before `/tracer:verify`'s human review. The
verifier may run the panel first, so the person reviewing gets a screen whose
obvious problems are already gone. The panel is a step, not a gate: it adds no
row to the gate table. Real audience tests (three to five people per audience,
per rule 10) are still required before any production code.

## Not checked by the panel

Always state, at the end of the report: the screens it did not reach and the
widths it could not measure; what real users think; whether the screen is worth
building. The panel cannot answer those.
