---
name: panel
description: Run a synthetic user panel before real-user testing - for a product with screens, personas built from the audience profiles navigate the interface read-only in Chrome; for developers and integrators (an API, SDK, CLI or library), they walk the docs and the code and run the samples. They think aloud, answer a fixed question set and measure, and the report counts each finding by persona - a pre-filter that never replaces real users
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

**Choose the mode from the audience profile.** If the profile's `Surface they
use` is an API, SDK, CLI or library (the audience is developers or integrators),
run developer mode (section 7): such a product has no screens, so its interface
is its documentation and its code. A product with
both screens and a developer API runs each surface in its own mode. Otherwise,
sections 1 to 6 apply.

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
- **Age range, with its source, and how it relates to design.** The range comes
  from the audience profile's `Age and its source` field; a card with no source
  states no age. Presbyopia is common from about 45 (a general fact, not a claim
  about this audience): the card says what it means for this product.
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

Screen mode only (developer mode, section 7, runs without Chrome). Use the Agent
tool: one subagent per persona, all in parallel, each given only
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
5. **Runs at its device width** (phone 390 x 844, tablet 768 x 1024,
   desktop 1440 x 900). Every panel on a public page has at least one phone
   persona, and phone is the width of every urgent flow. Chrome window
   resizing usually changes nothing, so do not rely on it: serve, next to the
   page and from the same origin, a wrapper `m.html` holding
   `<iframe src="index.html" style="width:390px;height:844px;border:0">`,
   open the wrapper, and read and measure through
   `document.querySelector('iframe').contentWindow` (check its `innerWidth`
   is 390 before anything else). A screenshot is a zoom on the iframe's
   region. If no method gives the width, write "width not measured" and do
   not claim the screen was checked at that width: a phone panel that never
   reached 390 is not a phone panel.
6. **Opens a directly readable URL.** A page inside a cross-origin iframe
   (a claude.ai artifact, an embed) cannot be read or measured. Serve the
   mock locally (`python3 -m http.server`) or from a preview deploy, and give
   the persona that URL.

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

- **Contrast ratio:** layout-inspector `check_design_system` (text contrast on
  the real render), or the design catalog's `check_contrast` on the colours from
  `getComputedStyle`. Thresholds: 4.5:1 for text, 3:1 for large text and controls (WCAG 2.2 AA).
- **Target size:** layout-inspector `accessibility_spatial`, or
  `getBoundingClientRect` on each control. Threshold: at least
  24 × 24 CSS px (WCAG 2.2 AA, 2.5.8).
- **Spacing:** the gap between neighbouring targets, from `getBoundingClientRect`.
- **Horizontal scroll:** `document.documentElement.scrollWidth` against
  `clientWidth`. Any excess is a finding.
- **Text size:** the computed `font-size` from `getComputedStyle`.
- **First screen on the phone (390 x 844):** the top and height of the
  header, any banner and the hero image, and whether the headline and the
  main action are inside the first 844 px. Sticky or fixed elements together
  taking more than 25% of the height, or a hero image taller than 40% of it,
  are findings: the persona sees chrome and a photo, not the page.

The javascript_tool only reads the page. A script that changes it is not a measurement.

## 4b. Visual identity, apart from contrast

Contrast (section 4) says nothing about the theme, the palette, the navigation
or the shapes: a screen can pass every contrast ratio and still be the wrong
look for its audience. So, on every screen mode run, each persona answers
these items from its own card (its age, device and context), each with a
finding or the words "reviewed, no finding":

1. **Theme luminosity, per theme offered.** For each theme the design system
   offers (light, dark, both, from `design-system.md`), does this persona read
   it comfortably in its context? Name the theme, the measured text contrast,
   and whether the persona's age, device or light (a phone in the sun, a
   shared screen, reading glasses) makes it the wrong choice.
2. **Themes expected.** Does the audience's genre and context expect a theme
   the product does not offer? Compare with the profile's `Expected themes`
   and its source. A product with one theme (dark only, or light only) gets a
   finding unless `design-system.md` carries the reason for it, signed by the
   outcome owner.
3. **Palette.** Does it fit the client's world and the genre the audience
   brings, or does it look like a template?
4. **Navigation pattern.** Where the navigation lives, and what it takes at the
   persona's width: a horizontal bar that runs off the edge or wraps into
   several rows, a menu with no way to collapse, a sidebar that could be
   hidden and is not.
5. **Icons.** One library, one size and stroke, each icon readable by this
   persona, and its meaning clear without its label.
6. **Favicon, app icon and share image.** Tested in section 6c; the item is
   answered there, and the report points to that result.
7. **Shapes.** Radii, borders and shadows: one system, applied where it means
   something, not one card style everywhere.

A finding here follows section 5's severities and count rules, and its evidence
is a screenshot path, a measure or a quote.

## 4c. What is missing

Each persona also lists what it expected to find and the product does not
offer: an option, a theme, a shortcut, a collapsible sidebar, a help path, a
way to change the text size. Every item needs a source: the product the persona
already uses (named in its card), or the audience profile. An expectation with
no source is listed as "hypothesis, no source" and never counted as a finding.
Items are counted by persona like any finding (section 5), and go to the same
rework or next-round list (section 6).

## 5. Report

Write `docs/tracer/panels/<date>-<capability>.md` (template
`${CLAUDE_PLUGIN_ROOT}/templates/panel-report.md`):

- The persona cards, as run.
- Each screen reached, at which width, and each screen not reached, with why.
- The visual identity table (section 4b): every item, each with its finding or
  "reviewed, no finding", and the theme rows one per theme offered.
- The missing-options table (section 4c), or "none raised".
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

## 6b. Severity is not voted

A finding about **safety or discretion** (the product could expose the
person, put them at risk, or reveal their situation to someone else) is
**blocks**, even when one persona of the panel raises it and the others
prefer the risky option. Count personas for preference, never for safety.

## 6c. Asset mode

Icons, the share image and the app icon are tested like screens, with the
same personas. Render each variant at its real size and in its real
context, side by side: 16, 32 and 64 px; a light and a dark browser tab; a
phone home screen among other app icons; the link preview of the channel
the audience shares on (WhatsApp, email). Add a 16 px view enlarged with
nearest-neighbour so blur shows. Each persona answers: can I find it again
among ten others, do I know whose it is, can I read it in both tabs, what
does it make me feel, and could it expose me (the profile's `Discretion`).
Check each icon's contrast against both tab colours with `check_contrast`.

## 7. Developer mode

For developers and integrators the interface is the documentation and the code.
There are no screens to reach, no Chrome tab and no measured items of section 4.
A persona walks what its developer would read, and runs what they would run.
Samples run as written, in a scratch directory outside the repository, and the
panel changes no file in the product.

### Personas

Four to eight, from the developer audience, as in section 1, with the developer
fields of the card: stack and language, years building or integrating APIs, the
deadline and patience, the integration goal in their words, and the tools they
reach for first (curl, an SDK, Postman, an AI agent through MCP or the OpenAPI
spec). Vary them: a senior backend developer integrating under a deadline; a
junior developer on a first integration; a frontend developer consuming the API
from a browser; an AI agent that calls the API from its OpenAPI spec or MCP
server. Years and stack come from the profile, never from the model.

Model and effort follow section 2. A skimmer reads the README and the first
endpoint, then stops. A meticulous reader walks every endpoint it is asked to
check and runs every sample.

### What each persona walks, instead of screens

1. **README:** can it make a first successful call from this alone?
2. **Quickstart:** does it run as written?
3. **OpenAPI or Swagger reference:** every endpoint, its schemas, a request and
   a response example, the error bodies, and the auth.
4. **CHANGELOG:** the versions, and each breaking change marked as one.
5. **Error messages:** what happened, and how to fix it.
6. **SDK or CLI help text:** what `--help` and the public docstrings say.
7. **Code samples:** whether they run, as written.
8. **The code:** naming, comments that explain why, consistency between modules.

### The questions

Fixed set. Each answer is a yes or no, or a number, and the place (a file and
line, or a path in the reference):

1. Can I make my first successful call in under N minutes from the README
   alone? N is the profile's `Time to first successful call`; the time is
   measured below, or "not measured".
2. Does every endpoint have a request and a response example, and is every
   error code it returns documented?
3. Is the auth flow explained end to end: how to get a credential, where it
   goes, when it expires, what a 401 and a 403 mean?
4. Do the docs match the running API? (the spec against real responses, below)
5. Is a breaking change discoverable from the CHANGELOG, marked, with the step
   to migrate?
6. Does each error message say what happened and how to fix it?
7. Would I understand this module from its comments?
8. What is this for me, and would I use it? (the value question)

### Measured, not judged

Each item below is run, its output is recorded, and a number is written. When it
cannot be run, the report says "not run" and the reason.

- **Quickstart run:** run the quickstart's commands in order against a
  non-production environment, when one exists. Record each command, its exit
  code, and the seconds from the first command to the first successful call. No
  non-production environment: "not run: no non-production environment". Never run
  the quickstart against production.
- **OpenAPI validation:** validate the document with a validator. For a YAML or
  JSON spec, this command (exit 0 is valid; the errors are the findings):

  ```
  uv run --quiet --with openapi-spec-validator python -c "import sys, yaml; from openapi_spec_validator import validate; validate(yaml.safe_load(open(sys.argv[1]))); print(sys.argv[1], 'valid')" openapi.yaml
  ```

  Without `uv`, "not run: no validator available".
- **Spec against real responses:** for each documented GET path, call the
  non-production base URL with GET only, never POST, PUT, PATCH or DELETE. Compare
  the status code with the codes the spec documents, and the body's keys with
  the response schema:

  ```
  curl -s -o body.json -w '%{http_code}\n' "$BASE/items/1"
  uv run --quiet --with openapi-spec-validator python -c "import json, sys, yaml; s = yaml.safe_load(open(sys.argv[1]))['paths']['/items/{id}']['get']['responses']['200']['content']['application/json']['schema']; b = json.load(open(sys.argv[2])); print(sys.argv[2], 'keys not in schema:', sorted(set(b) - set(s.get('properties', {}))))" openapi.yaml body.json
  ```

  The key check reads one path's 200 schema with inline `properties`; a `$ref`
  is resolved by hand first, or the check is "not measured". A status the spec
  does not document, or a key the schema does not list, is a finding. A call that needs a credential uses only the test key the founder
  provides, never a production key, and the key is never written into the
  report. Without one: "not measured: no test credential".
- **Link check:** every relative link of each document resolves to a file. Run
  it from the document's own folder:

  ```
  grep -oE '\]\([^)#[:space:]]+' README.md | cut -c3- | grep -v '^https\?:' | sort -u | while read -r p; do test -e "$p" || echo "broken: $p"; done
  ```

  External links need the project's own link checker; without one, they are
  "not checked".

### Findings in developer mode

The same severities as section 5, read for a developer:

- **blocks:** the persona cannot make a first successful call, or cannot finish
  the auth.
- **confuses:** a call works, but the docs or an error message say the wrong
  thing about what happened: a documented field the response does not return,
  an error code missing from the reference, an error with no fix.
- **polish:** naming, comment quality, a sample that runs but reads badly.

The CORRECT line it breaks is the README line, spec path or CHANGELOG entry
that promises the behaviour.

Section 6 applies unchanged. A basic-expectation finding (the quickstart fails,
the spec does not validate, a breaking change is not in the CHANGELOG) goes
through the learning loop.

### Not checked in developer mode

The panel does not integrate with the real stack, does not test rate limits,
production data or the real deployment, and cannot say whether a developer would
choose this API over another. A real developer on a real integration answers
those.

## Where it fits

After a slice's mock or build, before `/tracer:verify`'s human review. For a
developer product, the same place: after the API or SDK is built, before review.
The verifier may run the panel first, so the person reviewing gets a screen whose
obvious problems are already gone. The panel is a step, not a gate: it adds no
row to the gate table. Real audience tests (three to five people per audience,
per rule 10) are still required before any production code.

## Not checked by the panel

Always state, at the end of the report: the screens it did not reach and the
widths it could not measure (or, in developer mode, the endpoints and samples it
did not walk); what real users think; whether the screen or the API is worth
building. The panel cannot answer those.
