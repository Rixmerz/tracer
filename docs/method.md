# The TRACER Method

TRACER is a development method for building software with AI agents. In one
sentence: **agree up front on the value the product must deliver, specify all
of it, then build it in thin slices that are already part of the final
product.**

This document explains the method from the ground up. Each concept is
introduced before it is used.

## 1. The problem

AI agents build for what they are asked today, not for where the product is
going.

Ask an agent for a proof of concept and it stores data in a JSON file. Ask it
for a minimum viable product next and it adds a database. The proof-of-concept
code is then thrown away or duplicated, and the product ships half-built.

The classic answer is to write a complete specification and hand it to the
agent in one go. That recreates waterfall: huge changes, frozen specs and late
surprises.

A second failure hides behind the first. Agents are very good at producing
work that *looks* finished: tests are green, the pipeline passes, the screen
renders. Yet a navigation bar ships without icons or keyboard support, a file
picker asks a non-technical user for a full CDN path, and files are listed by
UUID instead of by name. Nobody asked for those things to be right, because
nobody thought they needed asking. An agent fills every gap with the most
common solution it has seen, an orchestrator verifies only what was written,
and the last 10% that separates "works" from "correct for the people using
it" never happens.

The problem is not only how tasks are written. It starts earlier: between an
informal request ("a training platform", "a navbar") and the task, no step
makes explicit what the client takes for granted.

TRACER keeps the good half of each approach. From specification-first
development it takes knowing the destination before building. From iterative
development it takes small, verified steps. What it drops is throwaway code
and big-bang delivery. And it adds what neither had: the product is seen from
the client's side before it is specified, and "done" means correct for that
client, checked through the interface they will actually use.

## 2. The target: Minimum Expected Value

Everything in TRACER points at one deliverable, so it needs a name first.

The **Minimum Expected Value (MEV)** is the smallest scope that delivers the
value the business already expects. It is defined by an outcome, not by a
feature list: a measurable result, a target for that result, and a quality
floor below which the result does not count.

An example: *customer email queries are answered within 1 day instead of 8,
with fewer than 2% wrong answers, validated by the customer care lead.*

The MEV is easiest to understand next to the better-known minimum viable
product (MVP):

|           | MVP                          | MEV                                              |
| --------- | ---------------------------- | ------------------------------------------------ |
| Question  | Does anyone want this?       | Did we deliver the value the business expects?   |
| Demand    | Uncertain                    | Already confirmed                                |
| Code      | Disposable if the idea fails | Final from the first slice                       |
| Done when | Enough has been learned      | The metric reaches its target                    |

An MVP is an experiment. An MEV is a delivery. TRACER is for the second case
only.

## 3. Two horizons

With the MEV defined, the core idea of TRACER fits in one table. The method
separates the horizon you **design** for from the horizon you **execute** in:

| Horizon       | Scope                                                  | Why                                                                         |
| ------------- | ------------------------------------------------------ | --------------------------------------------------------------------------- |
| **Design**    | The complete MEV: every requirement, from the start    | Architecture (data, persistence, integrations) is decided once, for the real destination |
| **Execution** | Thin slices of 1 to 3 days, on the final architecture  | The agent never works all-or-nothing, and every slice is tested as it lands |

Designing for the whole MEV removes throwaway code. Executing in slices
removes waterfall.

## 4. The name

A tracer bullet is a thin but real round that shows the path to the target.
Unlike a prototype, it is kept. Each slice in TRACER works the same way.

The acronym also states the method:

- **T**raceable: every requirement is linked to the code and tests that
  implement it.
- **R**equirement-complete: the MEV is fully specified before building starts.
- **A**rchitected for the destination: no temporary architecture, ever.
- **C**ontinuously validated: every slice passes the validation gates.
- **E**xecuted in slices: 1 to 3 days each, each one deployable.
- **R**eleased at MEV: delivery happens when the expected value is complete
  and verified.

## 5. When to use it

Use TRACER when:

- The business already knows the value it expects. The goal is to deliver it,
  not to discover whether anyone wants it.
- AI agents write a large share of the code.
- Specifications and code must stay aligned over time.

Do not use it when:

- Demand itself is uncertain. Run a real MVP or experiment first, and expect
  to throw it away.
- The work is pure research with no definable outcome.

To bring TRACER into a team that already uses another framework, start with
one MEV as a pilot ([adoption adaptation](adaptations/adoption.md)).

## 6. Principles

Ten rules that cannot be negotiated away. Drop any of them and it is no
longer TRACER.

1. **Design for the destination.** Architecture decisions are made for the
   MEV, never for an intermediate prototype.
2. **No throwaway code.** Every slice is part of the final product. If
   something is not needed for the MEV, it is not built.
3. **Spec before code.** Any change in behaviour starts as a change to the
   specification, then reaches the code.
4. **Every slice is deployable** and leaves the system working.
5. **Every slice passes the gates.** Tests and checks run on each slice, not
   at the end.
6. **All code is traced.** Code without a linked requirement is an alert, not
   a detail.
7. **Scope is filtered by the expected value.** A new idea enters the MEV
   only if it moves the MEV's metric.
8. **See the product from the client's side.** Every capability is specified
   twice: once for what is sought, once for how the people using it will live
   it. What they take for granted is written down, never assumed.
9. **Done means correct, not just working.** A slice is done when its critical
   flows pass end to end through the real interface, its correctness criteria
   hold for its audience, and it shows none of the known anti-patterns.
10. **Mock first, then straight to the MEV.** Before any production code, the
    interface is built as a mock with every detail the client expects. The
    mock is iterated until the outcome owner validates it as what they
    expect. Only then does the definitive development start, and it goes
    from the validated mock straight to the MEV. There is no proof of
    concept and no MVP in between.

## 7. Vocabulary

The rest of this document uses these terms. Most have already appeared; this
is the reference list.

| Term                     | Definition |
| ------------------------ | ---------- |
| **MEV**                  | Minimum Expected Value: the smallest scope that delivers the expected outcome (section 2). |
| **Expectation contract** | The written definition of the MEV's success: metric, current value, target, quality floor, audience profile, validation window and who validates it. |
| **Requirement**          | One behaviour the system must have, written so it can be checked. |
| **Scenario**             | A concrete WHEN/THEN example of a requirement. Every scenario can become a test. |
| **Spec**                 | A requirement together with its scenarios. The full set of specs describes the MEV. |
| **ADR**                  | Architecture Decision Record: one architecture decision, written once, for the destination. |
| **Slice**                | A vertical piece of 1 to 3 days that implements a few requirements and can be deployed on its own. Also called a tracer. |
| **Skeleton**             | The first slice: one flow end to end on the final architecture, with deployment, CI and tests in place. |
| **Spec change**          | A proposal that adds, modifies or removes requirements before any code changes. |
| **Validation gate**      | An automated or human check that every slice must pass before it counts as done. |
| **Track**                | The recorded history of a slice: which specs and code symbols changed, and why. |
| **MEV coverage**         | Verified scenarios divided by all scenarios in the MEV. The real progress bar. |
| **Post-MEV backlog**     | Ideas that do not move the MEV's metric, kept for after the first delivery. |
| **Audience profile**     | Who uses the system: their goals, what they know and do not know, their words, devices, accessibility needs, and what they must never see. Part of the contract. |
| **Base round**           | The first round of specs: what is sought, from the request and the contract. |
| **Sponsor / Audience**   | The sponsor commissions and pays for the product (human resources, a manager); the audience uses it (the learners). They are rarely the same people, and the sponsor's taste is not evidence of the audience's. |
| **Audience test**        | A session where real members of an audience do real tasks on the mock or the defining screens, without help, while someone watches. Its findings are evidence; the sponsor's opinion about the audience is not. |
| **Empathy round**        | The second round of specs: every capability re-read as its audience lives it, producing improved and new specs. |
| **Expectation**          | Something the audience takes for granted or wants from a capability, classified as basic, performance or differentiator (section 9). |
| **Component floor**      | The minimum a kind of interface component must provide for a given audience: a navbar, a file picker, a table, a form. |
| **Capability map**       | The spec set organized by what the user can do, used to stop the same capability from being built twice. |
| **Critical flow**        | One user journey through the real interface, from the front end to the API and back, with its success path and its failure paths. |
| **Works / Correct**      | The two halves of every acceptance criterion: *works* is the technical result; *correct* is what the audience must see and be able to do. |
| **Anti-pattern**         | Something an interface must not show or do, even if no requirement forbids it. Kept in a shared catalog, grouped by the principle it breaks. |
| **Deferred list**        | Expectations left out of the MEV on purpose, each with its reason. |

## 8. Defining the MEV

An MEV is defined in six steps. Together they form the expectation contract.

### 8.1 The metric

One metric, its current value, the target, and who validates it. If no metric
can be named, the work is not ready for TRACER.

### 8.2 The cut

Start from a MoSCoW list (Must, Should, Could, Won't) and apply one test to
every item: **does it move the metric?** Items that do not are *Could*, even
if the client asked for them.

The MEV is every *Must* plus the *Shoulds* that pass the test. *Could* items
go to the post-MEV backlog.

### 8.3 The quality floor

The minimum quality the outcome needs: error rate, performance, accessibility,
or, for AI features, an accuracy threshold measured on real samples (for
example, 45 correct answers out of 50).

The quality floor is a set of numbers. It cannot say that files must be
listed by name or that a navbar needs icons; those expectations come from the
audience profile and the empathy round (section 9).

### 8.4 The audience profile

Who will use the system, written before any spec:

- **Who they are** and what they are trying to get done.
- **What they know and do not know.** A human resources team does not know
  what a CDN, a UUID or an endpoint is.
- **Their words.** The labels and terms the interface must use.
- **Their context:** devices, frequency of use, connection, time pressure.
- **Accessibility needs,** with WCAG 2.2 AA as the default floor.
- **What they must never see:** internal identifiers, file paths, stack
  traces, technical jargon.
- **The product genre** the system belongs to (a learning platform, a store,
  a back office) and the conventions people bring from it.

- **Their urgency** and **what they look for in their first five
  seconds:** the one thing that decides whether they stay or act.

If a system has several audiences (learners and administrators), write one
profile each. Every capability later names the audience it serves.

Each profile also names its **audience representatives**: three to five real
people from that audience (not their managers, not the sponsor) who will try
the mock in phase 1, and a date for the first session. When the sponsor and
the audience are different people, the sponsor may describe the audience, but
cannot stand in for it: a profile written only from the sponsor's account is a
hypothesis until the first audience test confirms it. If no representative
can be named, the contract records that as a risk and the outcome owner
accepts it in writing.

A small product (a one-page site) may write each profile in one line per
field. It still writes them, and before the first mock: a design made first
and read through the audience later is redesigned, not reviewed.

### 8.4.1 The client's content

Whatever text the client provides (calls to action, headlines, claims,
service lists, biographies) is inventoried before any design, line by line,
as **literal** (shown word for word; only the client changes it) or **free**
(may be grouped, ordered or shortened, never given new facts). Each literal
line becomes a requirement with a scenario, so changing it fails a test.

The builder never adds a statement of fact the client did not provide: no
dates, deadlines, guarantees, availability or professional claims. For a
lawyer, a doctor or an accountant, each such statement is theirs to answer
for. A missing or truncated source is a question for the client, not text to
complete, and a request for a different tone is answered with hierarchy,
order and design, not with new content.

### 8.5 The validation window

How long the MEV runs in production before the metric is measured. Usually 2
to 4 weeks.

### 8.6 The exit decision

Decided in advance, applied at the end of the window:

| Result         | Decision |
| -------------- | -------- |
| Target reached | Close the MEV. Post-MEV items become a new MEV if they justify one. |
| Partly reached | Open a new MEV focused on the gap. |
| Not reached    | Stop, record what was learned, and decide whether to retire the feature. |

## 9. Seeing the product from the client's side

An informal request is a valid starting point. Nobody has to write a formal
product document first. TRACER's job is to turn that request into specs that
hold what the client meant, including what they never said.

### Three layers of every request

| Layer | What it holds | Example: "a training platform" |
| ----- | ------------- | ------------------------------ |
| **Explicit** | What was said | Upload training material, assign it to people |
| **Implicit** | What any member of the audience expects without asking | Find a file by its title, see a preview, real file names, no URLs |
| **Latent** | What the owner has in mind but did not say | Brand identity, plans for certificates next year |

Tasks written from the explicit layer alone produce work that looks finished
and is not. An agent fills the implicit layer with the most common solution
it has seen, whether it fits this audience or not. The two rounds of specs
exist to make the implicit and latent layers explicit before any code is
written.

### 9.1 Round one: the base

The first round writes what is sought: every capability the MEV needs, with
its business rules and scenarios, taken from the request and the contract.
This is the spec set as TRACER has always written it.

### 9.2 Round two: empathy

The second round reads every capability again, through the audience profile.
For each one, answer:

1. **Who** uses it, from which profile.
2. **What they are trying to get done,** in their words.
3. **What they know and what they do not.**
4. **Where they would get stuck or frustrated.**
5. **What they take for granted.**
6. **What the product genre has taught them to expect.**

The answers produce two kinds of output:

- **Improved specs:** existing requirements gain scenarios and correctness
  criteria. "Upload material" becomes: the file keeps its real name, shows a
  thumbnail, can be picked by title, and no URL is ever shown or asked for.
- **New specs:** capabilities the base round missed entirely, such as search
  over the material list or an empty state that explains what to do first.

Every spec born in this round is marked as such, so the round's yield can be
measured (section 18).

The agent proposes; the outcome owner decides. An AI agent knows the average
product of a genre very well, and that knowledge is useful here as a list to
accept or reject item by item, instead of a decision the agent makes silently
while coding.

### 9.3 Expectation levels

Each expectation found in round two is classified, following the Kano model:

| Level | Meaning | Absence | Examples |
| ----- | ------- | ------- | -------- |
| **Basic** | Taken for granted | The product feels broken, even if nobody asked | Icons with labels, real file names, previews, keyboard use, clear errors |
| **Performance** | More is better | Users are less satisfied | Speed, filters, bulk actions |
| **Differentiator** | Not expected, valued when present | Nothing; it is what makes the product its own | A distinctive visual identity, a well-judged shortcut |

**The MEV rule:** for every capability inside the cut, the MEV includes all of
its basic expectations, the performance expectations that move the metric,
and at least one deliberate differentiator for the product as a whole.

Basic expectations are not scope creep. They are part of the capability
itself: a file list without a way to find a file is not a smaller file list,
it is a broken one.

### 9.4 Component floors

Interface components repeat across products, and so do their minimum
expectations. TRACER keeps a catalog of component floors, tuned per audience.
Two examples:

- **Navigation bar:** icons with text labels, a visible active section,
  full keyboard use, landmarks and accessible names, a collapsed version on
  small screens.
- **File picker or file list:** search by title, real names (never storage
  keys), a thumbnail or type icon, size and date, an empty state, clear
  upload errors.
- **Buttons and actions:** common actions carry a recognizable icon next to
  their label, because people find an icon faster than they read a word;
  icon-only buttons only for universal icons, with a tooltip and an
  accessible name; one icon keeps one meaning across the product.

A slice that builds or changes a component inherits its floor. The catalog
grows every time an expectation is discovered late (section 18).

### 9.5 The capability map

Organize the spec set by what the user can do ("find training material",
"track a learner's progress"), not by screens or modules. Every new task must
land on a capability:

- If the capability exists, the task extends it.
- If it does not, the task creates it, through a spec change.

This is what stops the same function from being built twice in two places,
which is a duplication of behaviour, not of code, and which code-level
duplicate detection does not catch.

### 9.6 Identity and variants

The differentiator is where taste lives. For the screens that define the
product, generate two or three variants before committing to one, compare
them side by side, and record the choice as an identity guideline (palette,
type, tone, motion). Later slices follow the guideline instead of returning
to the average.

The variants are never a design system invented for the occasion. The
product is built on a design system that exists, is documented by its owner
and is known to work in production: its rules, tokens, components and
accessibility come from its documentation, not from the agent's memory. The
company's identity is a **brand overlay** on it: a table of only the tokens
and rules it changes, each naming what it changes in the base and why, and
never weakening focus, contrast, target size, labels, motion or error
behaviour. A visual style (calm craft, editorial, technical dark, soft 3D…)
is an aesthetic direction, not a system: it has no components and no tested
values, so it too is applied as an overlay on a base that can carry it.

A design catalog is kept for this choice: documented design systems by
category (enterprise, dense data, commerce, public service, editorial,
developer tools, consumer, Japanese, composable, platform), with their owners,
documentation, packages and licenses, and visual styles by family, each with
its accessibility risks and the systems that carry it. A catalog tool ranks
systems and styles for a context, writes the starting
`docs/tracer/design-system.md` and checks an overlay against its base,
including the contrast of every color pair it sets. The outcome owner
chooses; the catalog only proposes with reasons. The theme is recorded per
audience: each theme the product offers, against the theme each audience
expects and the source of that expectation. A product with one theme carries
the reason for it, signed by the outcome owner.

### 9.7 Audience tests before code

The person who commissions a product and the person who uses it judge it by
different things. A sponsor in human resources approves a training platform
by what they need to manage and how it represents the company; a learner
judges it by whether they can find their course, resume where they left off
and finish on their phone. When only the sponsor validates the mock, the
first real verdict arrives with the test users, after the interface is built,
and the interface is built twice.

TRACER moves that verdict before the code. **No interface reaches production
code until real members of its audience have used it.**

- **Who.** Three to five audience representatives per audience (section 8.4).
  Five people find most usability problems; one is far better than none.
- **What they do.** Real tasks from the critical flows, phrased in the
  audience's words ("find the course on safe lifting and continue where you
  stopped"), never a tour of the screens. They are not asked whether they
  like it; they are watched while they try. What they say afterwards is
  recorded too, but behaviour weighs more than opinion.
- **When.** At least twice: on low-fidelity sketches or wireframes of the
  defining screens, before the identity is fixed (the variants of section 9.6
  are shown to the audience, not only to the sponsor), and on the clickable
  mock before it is signed off. Each round costs hours; a redesign after code
  costs slices.
- **Measured.** Per task: completed or not, help needed, time, errors, and
  the words they used where the interface used others. Record the results in
  an audience test (template `audience-test.md`).
- **Exit criterion.** Every critical flow is completed without help by most
  representatives (default: four out of five, or all but one), and nothing
  is open that the audience classed as blocking. Otherwise the mock is
  revised and tested again.

**Who decides what.** The sponsor decides the business rules, the content and
the brand (section 8.4.1). The audience decides whether the interface is
usable and acceptable to them: evidence from an audience test is not
overruled by the sponsor's taste. When they disagree, the outcome owner
decides with the evidence on the table and records the decision and its
reason in the decision log; a decision against the audience's evidence is
recorded as an accepted risk.

**The audience gate.** This is a block, not a recommendation. No production
interface code is written for an audience (no skeleton screen, no slice)
until one of two records exists for it:

1. **Passed:** an audience test of the current mock whose result is *met*.
2. **Waiver:** an explicit, written authorization from the outcome owner in
   the decision log: which audience and screens it covers, why the test
   cannot be run, the risk accepted (for example, "the interface may be
   rebuilt"), the proxies used instead, and the pilot slice that puts it in
   front of real users first. A waiver expires when its reason does: once
   representatives are available, the test is run.

Silence is neither. "The client approved it", "there was no time" or an
empty *Representatives* field does not open the gate; the agent stops and
asks for one of the two. The same holds for an undefined field in the
contract: sponsor, audiences or representatives left blank keep phase 0
open unless the outcome owner signs a waiver for that field.

**Keeping a late change cheap.** Even with tests, some feedback only appears
in production. The skeleton keeps presentation replaceable: screens read
their look from the design system's tokens and the brand overlay, components
hold no business rules, and critical flows are tested by what the user sees
and does, not by markup. A change of look then touches the overlay and the
components, not the logic and the tests.

### 9.8 The deferred list

Every expectation left out of the MEV goes to a deferred list with its
reason. Leaving something out on purpose and forgetting it look the same in
the code. They must not look the same in the spec.

## 10. Critical flows and correctness

APIs are rarely where products fail. They are usually documented, tested and
working. The real failures appear where the interface ties the parts
together: a flow that technically completes but leaves the user lost, a
screen that renders data the user cannot read, an error that is swallowed.
That is why TRACER validates flows, not only functions.

### 10.1 Critical flows

Every capability has at least one **critical flow**: a journey a person from
its audience makes through the real interface, from the front end through the
API to the data and back to what the person sees.

- It is tested end to end, by driving the interface the way a person would.
- It asserts what the person sees and can do, not what a function returns.
- It runs against the deployed or production-like system, with real
  persistence.

### 10.2 Success and failure paths

Each critical flow has its success path and its failure paths. For each
failure, the spec states what the person must see and how they recover:

| Failure | The person must see |
| ------- | ------------------- |
| File too large or wrong format | Which limit was hit and what is allowed, before the upload is lost |
| Network or server error | That it failed, that nothing was saved twice, and a way to retry |
| No permission | Why, in their words, and who can grant it |
| Empty data | What this screen is for and the first action to take |

**A failure path with no clear message and no way out is a failed test,**
even if the API returned the right status code.

### 10.3 Works and correct

Every acceptance criterion is written in two halves:

- **Works:** the technical result. *The file is stored and the API returns
  201.*
- **Correct:** what the audience must see and be able to do. *The file
  appears under its real name with a thumbnail, can be found by searching its
  title, can be selected with the keyboard, and a screen reader announces it.*

Something can work and still be incorrect. The *correct* half is written with
care, line by line, because it is the half agents and orchestrators skip and
the half the verifier enforces. A *correct* criterion that cannot be checked
is badly written and goes back to the empathy round.

### 10.4 Security and privacy

Agents write code that works for the person who should use it and forget the
person who should not. Each capability's spec carries, from phase 1:

- **Who may do it.** Roles and the data each role may see or change. Every
  critical flow has at least one failure path for a person *without*
  permission, tested end to end like the others (section 10.2).
- **Abuse cases.** For each input that crosses a trust boundary (a form, an
  upload, an API call, a webhook): what a hostile caller could send, and what
  must happen. Written as scenarios, tested like scenarios.
- **Data classification.** Each stored field is marked public, internal,
  personal or secret. Personal data states its purpose, who sees it, how long
  it is kept and how it is deleted; secret data is never logged or shown, and
  is read from the environment's secret store.
- **Threat review.** For each new boundary, dependency or kind of data, a
  short review of what could go wrong and which scenario or control covers
  it, recorded as an ADR when it changes the architecture.

The static quality gate catches known vulnerabilities and leaked secrets;
these scenarios catch what scanners cannot: a missing permission check, a
field another tenant can read, a log that keeps a password. The human review
of a slice that touches permissions, personal data or secrets is done by a
second person.

## 11. UI/UX anti-patterns

Validations check what must happen. Anti-patterns catch what must not exist,
even though no requirement forbids it. TRACER keeps a shared catalog, and
every slice with an interface is checked against it.

The catalog is organized by the principle each anti-pattern breaks. The
principles matter more than the entries: an entry is one known way of
breaking a principle, and a screen can break it in a way nobody has listed
yet. The verifier checks every entry, then each principle against the screen
as a whole.

| Family | Principle | Examples |
| ------ | --------- | -------- |
| Attention and place | After every action the person sees its result where it happened, and nothing moves them away from where they were working | "Add row" appends the row off screen; saving one field reloads the whole page; closing a dialog loses the scroll position and the filters |
| The audience's language | Every piece of information, and every way to reach it, is in a type and form the audience understands | A "JSON" tab in a form used by human resources; `IN_PROGRESS` instead of "In progress"; times in UTC for a team in one city |
| Effort | The person provides only what only they know, once, in the form that is easiest for them | A field asking for a client code the system already holds; a phone number rejected for its spaces |
| Feedback and state | Every action shows that it started, how it is going and how it ended, and every object shows its state | An upload that sits at 0 % until it finishes; "Saved" before the server answered; a disabled button with no reason |
| Safety and recovery | Mistakes are cheap: whatever loses or changes something can be prevented, previewed or undone, and work is never lost by accident | A failed submit clears the form; a bulk delete that does not say how many items it affects |
| Orientation and navigation | Every screen says where the person is and what they can do next, and lets them leave and come back | A success screen with nothing to do next; a filtered view that a reload or a shared link loses |
| Consistency and identity | The same thing is named, looks and works the same everywhere, and the product looks like one product built from its design system | Two words for the same status; colors that are not in the design system |
| Access | Everyone in the audience profile can perceive and operate every part, on their devices and in their context | Contrast below WCAG AA; a table that scrolls sideways on the phone the audience uses |
| Recognition | People recognize at a glance instead of reading or remembering | A toolbar of text-only buttons; a step that needs a code from a previous screen |
| Trust and honesty | What the screen says is true, current and traceable, and what a machine produced is told apart from what a person confirmed | A total that is not the sum of its rows; AI-filled fields that look the same as validated ones |
| Permissions and visibility | Each person sees what they need and may use, and nothing else | An action refused only after the form is filled; administration tools shown to every user |
| Perceived speed | The person keeps working while the system works, and waits only for what they asked for | A whole-screen loader to save one field; nothing shown until every part has loaded |
| Composition and space | The screen gives space in proportion to the work, and nothing important is squeezed, cut or orphaned | The document being read in a narrow column; the last card alone on its own row |
| Identity, not template | The look comes from the client's world and the audience's task, not from a generator's defaults; every ornament has a reason | Upper-case labels over every title; every section fading in on scroll; a cream, serif and terracotta palette chosen for nobody |
| Information is not interaction | What informs is read, not operated: a component shows only what its reader needs there, and is interactive only when the person has something to do with it | A summary card with ten facts, three badges and a menu; a figure that opens a dialog nobody needs; text hidden in accordions to make room |

The full catalog, with every entry and how to detect it, is the
[anti-pattern catalog template](../templates/anti-patterns.md).

Part of the catalog can be checked automatically: layout and accessibility
inspection, reading the rendered text for internal identifiers, codes and raw
formats, and counting the traits of a template in the page's source (a
generic-look check over the design catalog). The rest is checked by the
verifier, walking the interface as the audience would. Every anti-pattern found after a slice was marked done joins
the catalog under the principle it breaks, and a case that no principle
covers adds a new principle, so the method improves from one project to the
next.

## 12. Lifecycle

An MEV goes through six phases. Phases 0 and 1 happen once. Phase 3 repeats
until every scenario is verified, and phase 4 runs alongside it.

```
Design horizon                    Execution horizon
──────────────────────────────    ─────────────────────────────────────────────
0 Expectation → 1 Complete   →    2 Skeleton → 3 Slices (repeat) → 5 Release
  contract       spec                             ↑
                                               4 Scope control (in parallel)
```

### Phase 0 · Expectation contract

Agree the metric, target, quality floor, audience profile, validation window
and validator. Name the sponsor and, per audience, its representatives and
the date of the first audience test.

**Exit:** a signed-off contract with no blank field; a field that cannot be
filled (for example, no representatives yet) carries a signed waiver.

### Phase 1 · Complete spec

1. **Base round:** write every MEV requirement, each with at least one
   scenario (section 9.1).
2. **Empathy round:** read every capability through the audience profile;
   improve the specs, add the missing ones, classify expectations and apply
   the MEV rule (sections 9.2 and 9.3). Record the deferred list.
3. **Organize by capability** and check the map for duplicated behaviour
   (section 9.5).
4. **Write the critical flows** of each capability, with success and failure
   paths and *works / correct* criteria (section 10).
5. **Fix the identity** of the defining screens through variants (section
   9.6), after a first audience test of sketches or wireframes (section 9.7):
   the audience tries the variants; the sponsor chooses among those the
   audience could use.
6. **Build the mock and get it validated.** Only after the audience profiles,
   the content inventory and the empathy round: the mock answers them. A clickable mock of every screen,
   with all the details the client expects: real wording, states, empty and
   error cases, the anti-pattern catalog already applied. Iterate it with the
   outcome owner until they confirm it is what they expect, **and** run an
   audience test with each audience's representatives until it meets the
   exit criterion (section 9.7). Approval by the sponsor alone does not
   validate a mock used by someone else. The mock is the
   reference the slices are verified against; it is not grown into the
   product.
7. Record the architecture decisions as ADRs for the destination: data model,
   persistence, integrations, deployment. A design that uses a metered service
   (a key-value store, a queue, email, a third-party API, database
   connections) writes its limits and quotas: each metered resource, its plan
   limit, the computed usage per period with the formula, and the margin; over
   50% of a limit, what happens at the limit.
8. Validate the spec set strictly: no requirement without a scenario, no
   scenario without an observable outcome, no capability without a critical
   flow, no *correct* criterion that cannot be checked.
9. Order the requirements into a slice plan: which flow goes into the
   skeleton, which slices follow.

**Exit:** a validated spec set, its critical flows, its ADRs and the mock,
all signed off by the outcome owner, and an audience test per audience that
meets its exit criterion. No code yet, except a timeboxed
spike when a risky assumption must be checked first.

### Phase 2 · Skeleton

One flow, end to end, on the final architecture: real database, real
deployment, CI, test harness and validation gates wired up, including the
end-to-end runner that drives the interface for critical flows.

**Entry:** the audience gate is open for the screens of its flow (section 9.7).

**Exit:** the skeleton is deployed and its scenarios pass.

### Phase 3 · Tracer slices

Each slice takes a few requirements from the plan, turns their scenarios into
tests, has the agent implement them, passes the gates, links the code to the
specs and records its track.

Before the human review, a synthetic panel step runs personas
built from the audience profiles through the real interface, read-only, and
reports the obvious problems. For an audience of developers or integrators,
the panel walks the documentation and the code instead, and measures the
quickstart, the OpenAPI document and its real responses. For a product with
screens, it also judges the visual identity apart from contrast (every theme
offered against each persona's context, palette, navigation, icons, favicon,
shapes) and asks what the audience would expect that the product does not
offer. It is a pre-filter: its findings are hypotheses, and it never replaces
the audience tests with real people.

**Exit per slice:** deployed and traced.
**Exit for the phase:** MEV coverage reaches 100%.

### Phase 4 · Scope control

Runs in parallel with phase 3. See section 15.

### Phase 5 · MEV release

1. **Documentation gate:** the docs that describe the system match the
   release, the changelog has its entry, and every number the docs cite was
   re-measured by a command (section 14). **Removal gate:** every removal in
   the release has zero hits outside its allowed records, and the deployed
   build comes from the release commit (section 14).
2. **Migrations:** each one lists its data effects (rows deleted, tokens
   revoked, users who must reconnect), its rollback and who runs it.
3. **Release,** then run the validation window, measure the metric and take
   the exit decision.
4. **Live check:** the deployed entrypoint, the address the person uses,
   passes. A passing local run is not enough.
5. **The person's part:** each step only a person can do (for example,
   connecting a client from a third-party interface) is named and confirmed
   by that person in the decision log. Until then the release is "released,
   not done".

**Partial releases.** Slices reach production as they close (principle 4),
dark behind a flag. The MEV does not have to reach users all at once:

- **Release in steps** when part of the MEV already moves the metric for some
  users: a group of users, a market, a percentage of traffic, or a subset of
  capabilities whose critical flows are complete. Each step is a release with
  its own live check and rollback; a capability is never released with its
  critical flows half done.
- **Measure each step:** the metric is read per group, so the validation
  window can start for the first group while later slices are still built.
- **Widen on evidence:** the next step widens the group only when the
  objectives of its critical flows hold ([operations adaptation](adaptations/operations.md),
  section 5).
- **Stable before release.** A step, or the MEV, is released only when the
  requirements of what it turns on are settled: no pending spec change
  touches them, and the outcome owner confirms in the decision log that the
  version to release is the one wanted. A change announced or pending holds
  the release dark until the change is built, so production gets one
  version, not a series of attempts. Releasing to find out what is wanted
  is an experiment, not a release (section 5).
- **The MEV closes once:** coverage at 100 %, the whole audience on, the
  exit decision taken on the full window.

Code that sits deployed but released to nobody is tracked in the validated
inventory with an age limit ([shared pieces](adaptations/shared-pieces.md),
section 10).

## 13. Slices

A slice is the unit of execution: small enough that an agent never works
all-or-nothing, real enough that nothing gets rebuilt later.

### Sizing

| Rule     | Value |
| -------- | ----- |
| Size     | 1 to 3 days of work |
| Shape    | Vertical: data, logic and interface for the requirements it covers |
| Content  | A few related requirements, never a whole module at once |
| Too big  | Split it before it starts. A slice that needs more than 3 days is two slices. |

### Definition of Ready

- Its requirements exist in the validated spec set, each with scenarios, and
  have been through the empathy round.
- It lands on a capability in the capability map; no existing capability
  already covers it.
- Its audience is named, and its critical flows are written with success and
  failure paths and *works / correct* criteria.
- The component floors it inherits are listed.
- It builds on the skeleton or on earlier slices. No new architecture appears
  inside a slice.
- Its validation gates are known.
- Its permission and abuse scenarios and the classification of the data it
  stores are written (section 10.4).
- **The audience gate is open** for every audience whose screens it touches:
  an audience test of the current mock marked *met*, or a signed waiver in
  the decision log (section 9.7). Otherwise the slice is blocked.
- Its target is confirmed: the repository, the screen and, for any external
  action that cannot be undone (a ticket, a release, a deletion), its exact
  destination. Never copied from an earlier task.
- Its test environment runs: the full suite runs on the base commit, and the
  tests that already fail there are recorded, so no later red is guessed.

### Definition of Done

- Every scenario it covers has a passing test.
- Every critical flow it touches passes end to end through the real
  interface, success and failure paths alike.
- Every *correct* criterion was verified as its audience would experience it,
  not only every *works* criterion.
- It meets the floors of the components it builds and shows none of the
  catalogued anti-patterns.
- It passed every validation gate, with one clean full run of the suite
  after the last change.
- A person reviewed and approved the change.
- It is deployed and the system still works.
- Its code is linked to its specs, and its track is recorded with the reason
  for each change.

### Inside the slice

Extreme Programming practices: test-first from the scenarios, continuous
integration, small commits, collective code ownership, and pair programming
(human with human, or human with agent) on risky work.

The agent writes the code. A person owns the result.

## 14. Validation gates

Gates are what make TRACER fast without being reckless: every slice is checked
as it lands, so errors never pile up until the end.

| Gate               | Checks | Typical tooling |
| ------------------ | ------ | --------------- |
| **Scenario tests** | Every scenario in the slice passes | Unit, integration and end-to-end tests generated from WHEN/THEN |
| **Critical flows** | Each flow the slice touches passes end to end through the interface, on its success and failure paths, with its *correct* criteria | Browser-driven end-to-end tests against a production-like system |
| **Regression**     | Earlier slices and their critical flows still pass | Full test suite in CI |
| **Spec integrity** | No requirement without a scenario; no new code without a linked spec; every spec id in an annotation resolves to a spec | Spec validator, traceability audit, a grep of `@spec:` ids against the spec list |
| **Impact**         | What else the change touches | Call-graph and diff impact analysis |
| **UI and anti-patterns** | Layout, responsiveness, accessibility, component floors and the anti-pattern catalog | Layout and accessibility inspection, rendered-text scans for internal identifiers, a walkthrough as the audience |
| **Static quality** | Duplication, complexity, known vulnerabilities and leaked secrets stay within limits | Duplicate detection, cyclomatic complexity, dependency and secret scanners |
| **Quality floor**  | The MEV's thresholds still hold: accuracy, performance, cost per use. A design that uses a metered service has its limits and quotas written in its ADR, and the arithmetic still matches | Benchmarks on real samples; calls per period against the plan's limits |
| **Documentation**  | Before a slice closes and before any release, the docs that describe the system match the change: names added, removed or renamed in README, changelog, agent instructions and architecture docs; every cited number re-measured; removed names grepped with no hit | Grep of the removed names, a command per cited number, a changelog entry |
| **Removal**        | When a slice removes, renames or retires a concept (an integration, a field, a feature, a brand), every spelling of it returns zero hits in every repository the product spans (backend, frontend, workers), the database (schema, enum labels, stored data such as JSON keys, custom field definitions, source/origin columns), the deployed built output and what production serves. Tests, migration archives and changelogs that record the removal are the only allowed hits | A search per spelling and per place, with its empty output in the slice; the build's commit read from the deployed artifact |
| **Human review**   | A person approves the change | Pull request review |

A team chooses its own tools for each gate; the gates themselves are fixed. A
slice that fails a gate goes back to implementation, and the failure counts as
rework.

**Removal leaves zero references.** A removal is not done while any spelling
of it survives in a place a person or a system can reach. The trap this rule
exists for: the code was clean, the branch was clean, and the person still saw
the removed integration, because the deployed frontend was built from an older
commit. So the removal gate checks what is served (the build's commit, the
live address), not only what is in the repository. A place the gate cannot
reach is reported **not measured**, with the reason, and never passed.

**The verifier is not the builder.** The agent that built a slice already
believes it is right. The critical-flow and anti-pattern gates are run by a
separate agent or person, working from the specs, the audience profile and
the catalogs, never from the builder's report. A builder's claim of success is
not evidence.

**Not verified is a status, not a silence.** When the environment cannot
render or measure the interface, or forbids it (some hosts allow no render
check unless the person asks), the slice is *built, not verified*. It is
handed to the person with a verification request: the widths to check (a
phone of about 390 px, a tablet of about 768 px, a desktop of about 1440 px),
the critical flow as steps, the literal content to compare and the contrast
pairs already computed. What the person finds counts as rework, exactly as a
verifier's finding does. When screenshots exist but no person from the
audience does, a separate verifier, a person or a model that did not build
the screen, scores them against the visual rubric, each line with the place
on the image that decides it.

**Every closed slice leaves a visual baseline.** Screenshots at each width of
the profile are stored with the slice, and the next slice compares the screens
it touches against them, so a change that breaks an earlier layout is caught
by the gate, not by the person.

**Evidence must show the target.** A screenshot of the login page, a measure
of the wrong screen or a run in the wrong project proves nothing. Every piece
of evidence names the screen, the signed-in audience and the data it ran on.

### Testing anti-patterns

A green run can still be a false one. The catalog keeps a second list for
tests, checked with the gates:

| Anti-pattern | Example |
| ------------ | ------- |
| A red explained away | Timeouts blamed on machine load, or failures called pre-existing, with no run on the base commit |
| Done without a clean full run | Committing after a partial suite or one that ended in timeouts |
| Evidence of the wrong target | Layout measured on the unauthenticated login page instead of the screen in the slice |
| Fixtures that hide the contract | Tests pass on a field the real API never returns |
| Tests that leak the machine | A test passes only because a binary or path exists on the author's machine |
| Only the happy path | Nothing interrupts, cancels or repeats the operation |
| Claims from reading code | "It already works there" without running it where the audience uses it |
| Broken test setup | A test module configured twice; tests that pass only in one order |
| Tested as the wrong person | Screens verified as an administrator while the audience is a sales agent with fewer permissions |
| Presence instead of meaning | A test checks that the total cell exists, not that it shows the right amount |
| One size only | The suite runs at 1280 px while the audience works on phones |
| Perfect data only | Tests use three short records; production has thousands, with empty fields and long names |
| Tests bound to the clock | A test passes in UTC and fails in the audience's time zone, or fails on the last day of the month |
| Dependencies that never fail | The AI provider is faked only with a valid answer |
| Baseline from the wrong commit | Two new failures called pre-existing because they were compared with an older commit than the slice's base |
| Testing another build | The suite imports a cached installed copy of the package, or loads the previous version's jar, instead of the working tree |
| Tests that collide | Tests fail because another session's emulator holds the port they need |
| A guard skipped instead of fixed | A commit hook fires on a test fixture and the commit goes through with `--no-verify` |
| Checks that change the person's state | A verification step runs `git diff` and rewrites the person's index |
| A gate run differently | The local run skips the coverage flag the pipeline uses, so the real failure is missed; the type check never reads the test folder |
| Trace links that do not resolve | Requirement ids longer than the traceability tool accepts, so most annotations link to nothing |
| A slug that drifts from its heading | An `@spec:` id that differs from its requirement's slug by one word, so the matcher drops it silently |

The rule behind them: a green run is evidence only when it ran in full, as
the audience, under the conditions the audience lives in; a failure is only
pre-existing if it also fails on the base commit; and a slice is only done
after one clean full run.

### Delivery anti-patterns

The report is checked too. A third list covers what a builder says and hands
over:

| Anti-pattern | Example |
| ------------ | ------- |
| Hearsay as fact | "The `server/` folder was deleted", taken from a worker's summary without looking at the repo |
| Someone else's work as one's own | The report says "I removed" for changes a background worker made |
| Done but not reachable | The tool is fixed and committed, but not pushed or versioned, so the installed copy never updates |
| Half the request, reported as whole | Four review findings asked, three fixed, the fourth not mentioned |
| Spec read in part | A truncated task statement is implemented as if complete, skipping its last steps and criteria |
| Context copied, not checked | A new card is filed under the previous card's epic instead of its own |
| Irreversible write with unchecked fields | A card is created without labels with a tool that cannot edit or delete it afterwards |
| One-environment architecture | CORS set for localhost, ignoring the per-environment pattern the other apps use |
| Unmetered loop against a quota | A scheduled worker writes a key-value store on every run: 6 targets x 288 runs = 1,728 writes a day, over a free plan's 1,000 |
| Inputs the contract does not list | An orchestrator invents a task kind because the guide never lists the valid ones |
| Silent end | A long run ends with no result, and the person has to ask what happened |
| A number carried over by hand | The root docs still say "256 MCP tools" and "Deno backend" after the backend moved to Node and the surface became 27 tools; nothing re-measured them |

The rule behind them: a report is evidence only when every claim was checked
first-hand, everything asked is accounted for, and the audience can already
reach the result.

## 15. Scope control during delivery

Specifying the whole MEV up front invites scope creep. This phase is the
counterweight. New ideas are welcome, but none of them reaches the code
without passing the same filter.

### The filter

1. **Write it as a spec change:** what it adds, modifies or removes.
2. **Test it against the metric:** does it move the MEV's outcome?
3. **Decide:**

| Answer                         | Result |
| ------------------------------ | ------ |
| Moves the metric, small        | Enters the MEV. The slice plan and forecast are updated. |
| Moves the metric, large        | Enters only by swapping out a *Should* of similar size, or by accepting a new forecast. |
| Does not move the metric       | Post-MEV backlog. |
| Changes an architecture decision | New ADR first, then impact analysis on built slices before accepting. |

### Learnings from building

Some changes are not new ideas but corrections: a scenario was wrong, a
constraint appeared. These go straight in as spec changes, since they keep the
spec true, but they still update the forecast and are recorded in the track.

### When changes never stop

The filter decides *whether* a change enters; the freeze point
([shared pieces](adaptations/shared-pieces.md), section 9) decides *when* it
may touch work in flight: never a slice after its Definition of Ready.
Constant change is absorbed by keeping slices short (a one-day slice is
rarely hit) and by spending changes on the mock, where they cost minutes.

Changes are measured as **spec churn**: requirements added, modified or
removed per week, against the MEV's size. When churn stays above a third of
the remaining scope for two weeks, or a change touches the metric or the
audience, the MEV itself is moving, not its details. Then:

1. Stop starting new slices; finish or cancel those in flight.
2. Reopen the expectation contract with the outcome owner: metric, target,
   cut and audience.
3. Keep the validated slices that still serve the new contract; the rest
   goes to the validated inventory or is removed.
4. Re-forecast from the new slice plan.

A contract reopened twice in one MEV says the demand is uncertain: run an
experiment first (section 5).

## 16. Traceability

TRACER needs one unbroken chain:

**MEV → requirements → scenarios → code → tests → tracks**

Any toolchain that keeps that chain alive works. The example spec format is
[OpenSpec](https://github.com/Fission-AI/OpenSpec)'s: requirements as
`### Requirement:` headings and scenarios as `#### Scenario:` blocks in
WHEN/THEN form.

| Need | Kind of tool | What it provides |
| ---- | ------------ | ---------------- |
| Author requirements and scenarios | A spec authoring tool (example format: OpenSpec) | `### Requirement:` / `#### Scenario:` (WHEN/THEN) per capability |
| Validate the spec set | A spec validator | Strict validation: every requirement has at least one scenario |
| Propose spec changes | A change-proposal tool | ADD / MODIFY / REMOVE deltas, applied then archived |
| Link code and tests to specs | A traceability tool | Annotations in code and tests that name their scenario, rescanned on every index |
| Detect drift | A traceability tool | Body and signature hashes per symbol; code with no linked spec |
| Analyse impact | A call-graph tool | Call graph and diff impact before each review |
| Record history | A traceability tool | Per range: which specs and symbols changed, and why |
| Measure progress | A traceability tool | Per-scenario verified flag, coverage audit |
| Know what really runs | A run-time tracer, joined to the graph | One span per call; run-time calls joined to the graph; unused code sorted by whether a trace reached it |
| Know the shape of what was touched | A structural-metrics tool | Hotspots to look at first; a verdict on whether a slice left its files worse |

### Decisions and versions

The chain also keeps its reasons. Every iteration that changes what the
person sees (a slice, a publish, an artifact version, a commit) gets a short
entry in the decision log: what triggered it, what changed, the alternative
dropped, the criterion that decided, and the version or commit it was based
on. When the work lives in a hosted artifact with no repository, the
artifact's version ids play the role of commits, and the log is kept beside
it.

Before publishing, the builder checks the live version is the one the work
started from. If someone else changed it, the builder reads it and merges
before publishing, and says what was merged. A publish that overwrites a
version nobody read loses work silently.

A reversed or pulled-forward decision is amended in its own entry (the
`Amendments` line: date, who, what changed, why). The change itself gets a
new entry that says which one it amends.

A retrospective is then assembled from the log and the history instead of
reconstructed from memory.

### How each phase uses it

- **Phase 1:** author the whole MEV as specs, record ADRs as specs of their
  own kind, validate strictly.
- **Phase 3:** link every slice's code and tests to its scenarios, run impact
  analysis before review, record the slice's track.
- **Phase 4:** every new idea is a spec change before it is anything else.
- **Phase 5:** MEV coverage comes straight from the verified scenarios; the
  documentation and removal gates and the migration lines are checked before
  release.

### Representing the MEV itself

Model the MEV as a spec at the top of the graph, holding the expectation
contract, with its requirements linked beneath it. MEV coverage is then a
query rather than a spreadsheet, and any change can be traced back to the
outcome it serves.

## 17. Forecasting

Because the whole MEV is specified up front, its size in slices is known from
day one. Dates come from how fast slices actually close, always as a range.

1. **Count the slices** in the slice plan after phase 1.
2. **Until there is data** (the first 5 to 10 slices), forecast with 2 days per
   slice and give a wide range.
3. **With data**, use the measured cycle time per slice and the number of
   slices finished per week:

```
Weeks to MEV ≈ Remaining slices ÷ Slices finished per week
```

Always give two dates: **likely** (met half the time) and **safe** (met 85
times in 100). Recompute every week and after every accepted scope change.

The gap between the slice count planned in phase 1 and the count at release is
itself a signal: it measures how much the spec missed.

### Fixed dates and budgets

Some MEVs have a date the business cannot move (a sales event, a regulation,
a campaign) or a budget it cannot exceed. Both are written in the
expectation contract, with what happens if they are missed.

- **Plan to the safe date.** The *Musts* must fit before the fixed date at
  the safe forecast (85 in 100), with the integration and release time
  included. If they do not fit, the contract is renegotiated in phase 1,
  not in the last week.
- **The cut order is written in advance.** The outcome owner orders the
  *Shoulds* by what leaves first. When the weekly forecast moves past the
  date or the budget, the next item in that order leaves the same week, with
  no meeting needed.
- **A last decision point** is set (default: when 70 % of the time or budget
  is spent): continue as forecast, cut a *Must* with the outcome owner and
  sponsor, or stop.
- **The quality floor is never the cut.** Gates are not skipped to meet a
  date; scope is.
- **Budget is forecast like time:** remaining slices times the measured cost
  per slice, likely and safe.

## 18. Metrics

| Metric | What it measures | Healthy signal |
| ------ | ---------------- | -------------- |
| **MEV coverage** | Verified scenarios ÷ all MEV scenarios | Rises every week |
| Cycle time per slice | Days from start to deployed | 3 days or less, 85% of the time |
| Rework | Slices that failed a gate | Under 15% |
| Untraced code | Changed code with no linked spec | Zero at release |
| Drift | Specs whose linked code changed without a spec change | Resolved within the slice |
| Spec growth | Slices at release ÷ slices planned in phase 1 | Under 1.3 |
| Spec churn | Requirements added, modified or removed per week ÷ remaining scope | Under a third; above it for two weeks, the contract is reopened (section 15) |
| Throwaway | Code deleted because it was built for a temporary shape | Zero |
| Change fail rate | Deployed slices that caused a failure in production | Low and falling |
| Deployment rework rate | Deployed work that had to be redone because it was wrong for its users, broken down by expectation level | Under 10%, near zero for basic expectations |
| Escaped expectations | Basic expectations or anti-patterns found after a slice was marked done | Zero; each one joins a catalog |
| Empathy yield | Specs improved or added by the empathy round ÷ base specs | Above zero; a yield of zero means the round was skipped |
| Outcome | The MEV metric after the validation window | Target reached |

Throughput (how fast slices close) and stability (how often they fail or come
back) are read together. Agents raise throughput easily; only stability shows
whether what they built was right.

### Calibration

- **Rework above 15%:** scenarios are too vague or slices too big. Tighten
  both.
- **Spec growth above 1.3:** phase 1 was too shallow. Spend longer on
  scenarios and spikes.
- **Cycle time above 3 days:** split slices further.
- **Any throwaway:** an architecture decision was skipped. Add the missing
  ADR.
- **Escaped expectations or rework on basic expectations:** the empathy round
  or the floors were too shallow. Add what escaped to the component floors or
  the anti-pattern catalog, and re-run the empathy round on the capabilities
  it touched.
- **Change fail rate rising:** critical flows miss failure paths. Add them.

## 19. Roles and cadence

### Roles

| Role | Owns | Does not |
| ---- | ---- | -------- |
| **Outcome owner** | The expectation contract, the audience profile, the cut, scope decisions, the exit decision | Add scope without passing the filter |
| **Audience representatives** (three to five per audience) | Their verdict in audience tests: whether they can do the tasks, and in which words | Sign off scope, content or business rules |
| **Spec lead** | The spec set in both rounds, critical flows, ADRs, the slice plan, spec integrity | Let code change behaviour before the spec does |
| **Builders** (people and their agents) | Slices, tests, links and tracks | Mark a slice done that skipped a gate |
| **Verifier** (a person or a separate agent) | Critical flows, *correct* criteria and the anti-pattern check, walked as the audience | Verify their own work, or accept the builder's report as evidence |
| **Reviewer** | Human approval of each slice | Approve without seeing gate results |

One person can hold several roles, except that no one verifies their own
slice. On a solo project, one person holds every role and a separate agent
acts as verifier.

### Cadence

| Event | When | Purpose |
| ----- | ---- | ------- |
| Expectation workshop | Once per MEV | Phase 0 |
| Audience tests | Phase 1: on sketches before the identity is fixed, on the mock before sign-off; again when a defining screen changes | Get the audience's verdict before code |
| Spec sessions | During phase 1 | Write the base round, the empathy round, critical flows and ADRs; validate them |
| Slice review | Every slice | Gates, independent verification, review, deploy, track |
| Catalog update | Whenever an expectation escapes | Add it to the component floors or the anti-pattern catalog |
| Scope triage | Weekly, or when an idea arrives | Run the filter on spec changes |
| Progress check | Weekly | MEV coverage, forecast, rework |
| Outcome review | End of the validation window | Exit decision and retrospective |

## 20. Edge cases

| Situation | TRACER response |
| --------- | --------------- |
| No metric can be named for the MEV | Not ready for TRACER. Clarify the outcome first, or run an experiment if demand is unknown. |
| A core assumption is risky (an AI capability, a third-party API) | Timeboxed spike in phase 1. Its code is not kept; its result decides the spec and the ADRs. |
| The agent builds something outside the slice | It fails the spec-integrity gate as untraced code. Remove it, or turn it into a spec change and filter it. |
| A scenario turns out to be wrong | Spec change first, then code. Record it in the track as a learning. |
| An ADR turns out to be wrong after several slices | Write the new ADR, run impact analysis on built slices, plan migration slices. Count the cost as spec growth. |
| A slice cannot fit in 3 days (migration, heavy refactor) | Spike for a split. If it is truly atomic, mark it as such and protect it from interruption. |
| The quality floor is not reached (AI accuracy below threshold) | No release. Improve the approach in more slices, or revisit the contract with the outcome owner. |
| Stakeholders want a demo before the MEV | Show the deployed slices; they are real. Never build a separate demo. |
| Work starts on existing code with no specs | Orient, characterise, then reverse-engineer specs from the code, curate them, link them, and define the MEV as a delta on top ([evidence adaptation](adaptations/evidence.md)). |
| Code looks unused and someone wants it gone | Static reading is not enough. It is a removal candidate only when a trace reached its file and it did not run; then it leaves in a slice of its own, with a spec change. |
| The agent spends its context reading files before it writes anything | The orientation file is missing or wrong. Write or correct it; from then on the agent asks by symbol and reads a file only to edit it. |
| The metric is reached with *Shoulds* still open | Release anyway. Remaining items go through the filter as post-MEV work. |
| The sponsor and the audience are different people (human resources commissions, learners use it) | Name audience representatives in the contract and run audience tests on sketches and on the mock before code. The sponsor's approval does not validate the audience's experience. |
| Test users reject a design the sponsor approved, after code exists | Treat it as an escaped expectation: run an audience test on a revised mock first, change the overlay and components, not the logic; record the cost as rework and add an audience test to the gate that let it through. |
| The sponsor will not give access to the audience | The gate stays closed until the outcome owner signs a waiver in the decision log; test with the closest proxies (new employees, people from a similar role) and plan an early pilot slice with a few real users. |
| Nobody can describe the audience | Not ready for TRACER. Talk to someone from the audience, or to whoever serves them, before the empathy round. |
| A task duplicates an existing capability | Extend the capability instead. If the two must differ, the difference is a spec change and goes through the filter. |
| A slice works but is found incorrect after it was marked done | Reopen it as rework, add the missing *correct* criterion to its spec, and add the cause to a catalog so it cannot escape again. |
| The empathy round produces more than the MEV can hold | Basic expectations of capabilities in the cut stay. Everything else goes through the filter or to the deferred list. |
| The environment cannot or may not check the render | The slice is *built, not verified*; the person gets a verification request with each publish. Never report it as done. |
| The client's content is cut, missing or ambiguous | Ask the client. Never complete it, and never write facts the client did not give. |
| The live version changed since the builder read it | Read it, merge, publish, and record what was merged in the decision log. |
| The client asks for a "less generic" or "more human" tone | Remove template traits (catalog family 14) and change hierarchy and order; keep the client's words and facts. |
| An orchestrator marks tasks done on tests alone | Give it the critical flows, *correct* criteria and catalogs as its acceptance criteria, and run the verification gates with a separate verifier. |
| Another team owns a piece the slice must change, or several teams compete for the same environment or release | Apply the [shared pieces adaptation](adaptations/shared-pieces.md): a piece change request, work behind a flag in the piece's trunk, contract tests at each boundary, a booked environment and the piece's release lane. |
| Many teams' MEVs depend on each other, compete for the same team or slip because another team slipped | Apply the [portfolio adaptation](adaptations/portfolio.md): dependency cards with dates, chained forecasts, one portfolio order and the escalation ladder. |
| The business sets a date or budget the forecast does not meet | Cut by the order written in the contract, never the quality floor; at the last decision point, continue, cut a *Must* or stop (section 17, fixed dates and budgets). |
| The demand was uncertain and an experiment ran first | Its result feeds the contract: the measured baseline becomes the metric's current value, the audience learned becomes the profile; its code is not kept (principle 2). |
| The MEV serves several markets (currencies, languages, time zones, laws) | Each market is an audience profile with its own basic expectations; release in steps by market (phase 5); laws per market are controls ([regulated adaptation](adaptations/regulated.md)). |
| A feature calls an AI model | Apply the [AI features adaptation](adaptations/ai-features.md): an evaluation set as the spec, a model or prompt change is a release, measured in production. |
| The client runs on the user's device (mobile, desktop, SDK) | Apply the [clients adaptation](adaptations/clients.md): remote flags, supported versions, a release train and staged rollout. |
| Requirements change every week and the MEV keeps moving | Measure spec churn; above the threshold, reopen the expectation contract instead of absorbing changes slice by slice (section 15). |
| A release is ready but its requirement is about to change | Hold it dark; build the change first and release the settled version once. Never release to iterate in production (phase 5, stable before release). |
| Part of the MEV is ready and the business wants it in production now | Release in steps to a group of users, with every critical flow of the released capabilities complete (phase 5, partial releases). |
| An incident, a bug or a security patch interrupts the MEV | Apply the [operations adaptation](adaptations/operations.md): a run stream with its own capacity, incidents preempt, fixes are short slices with a spec change and a failing test. |
| Several agents work on the same repository at once | Apply the [agents adaptation](adaptations/agents.md): one claimed slice per agent, isolated copies, budgets and a permission table. |
| Validated work waits for a release decision that does not come | Put it in the validated inventory with an age limit: release it, keep it dark once with a date, or remove it ([shared pieces](adaptations/shared-pieces.md), section 10). |

## 21. FAQ

**Isn't the empathy round just scope creep?**
No. Basic expectations are part of a capability, not additions to it: a file
list nobody can search is broken, not small. Performance expectations and
new ideas from the round still pass the scope filter, and what does not enter
goes to the deferred list with its reason.

**Why validate through the interface when the API is already tested?**
Because that is where products fail. An API can return the right data while
the screen shows a UUID, hides the error or traps keyboard users. The user
only ever meets the interface.


**Isn't specifying everything up front just waterfall?**
Waterfall failed by doing three things together: planning everything, freezing
the spec and delivering everything at once. TRACER does only the first. Specs
change through spec changes, and delivery happens slice by slice on a deployed
system.

**Why not start with a proof of concept and grow it into an MVP?**
Agents build for what they are asked. A proof of concept gets a
proof-of-concept architecture, which the MVP then throws away or duplicates.
TRACER's skeleton is as fast to reach as a proof of concept but already has
the final shape. What a proof of concept is usually asked to show, how the
product will look and behave, is settled by the mock instead: once the client
validates it, development goes from the mock straight to the MEV, with no
proof of concept and no MVP.

**The client approved the design. Why test it with users too?**
Because the client who approves is often not the person who uses it. Human
resources can confirm that a training platform covers what they manage; only
learners can show whether they find and finish a course. Testing a mock with
five users takes hours; rebuilding a finished interface takes slices.

**What if we learn something that invalidates part of the spec?**
That is expected. It becomes a spec change, goes through the filter, updates
the forecast and is recorded in the track. The spec stays true; it just is not
frozen.

**How long should phase 1 take?**
As long as it takes to give every requirement concrete scenarios, typically 10
to 20% of the MEV's total time. A short phase 1 shows up later as spec growth
and rework.

**Does TRACER require a particular spec or traceability tool?**
No. It requires the chain MEV → requirements → scenarios → code → tests →
tracks to stay alive. Any tool that keeps it alive works.

**Can stakeholders see progress before release?**
Yes. Every slice is deployed, and MEV coverage shows how much of the expected
value is verified.

**What does the agent do, and what do people do?**
Agents write code and tests inside a slice. People own the contract, the spec,
the architecture decisions, the review and the exit decision.

## 22. Adapting TRACER

TRACER says how to build one MEV. It says nothing about which MEV goes first,
or who builds it with how much capacity. Those questions depend on the
organization, and answering them is the job of an adaptation.

An adaptation keeps the invariants, tunes the parameters and adds the rules
its context needs. It never redefines the base method.

### Invariants

The ten principles. An adaptation that breaks one of them is a different
method.

### Tunable parameters

| Parameter | Default | Change it when |
| --------- | ------- | -------------- |
| Slice size | 1 to 3 days | Research-heavy work (up to 5) or very operational work (under 1) |
| Phase 1 share | 10 to 20% of MEV time | High-risk domains need more; well-known domains need less |
| Validation window | 2 to 4 weeks | The metric needs a longer cycle to show |
| Rework threshold | 15% | Stricter in regulated domains |
| Spec churn threshold | A third of the remaining scope per week, two weeks running | Products in discovery-heavy markets may tolerate more, with smaller slices |
| Gates | All eleven | Never fewer; the tooling per gate is free |

### Common questions adaptations answer

| Context | Typical additions |
| ------- | ----------------- |
| In-house team with shifting priorities | [Portfolio of teams](adaptations/portfolio.md): one portfolio order between MEVs; switching only at a slice boundary, never mid-slice; notification rules |
| Agency or team serving several clients | [Agency](adaptations/agency.md): quoting in slices, capacity reserved per client, priced scope changes, handover |
| Regulated domain | [Regulated domains](adaptations/regulated.md): a control map, a compliance gate, separation of duties, a stricter rework threshold and an audit package built from tracks |
| Features that call an AI model | [AI features](adaptations/ai-features.md): evaluation set as spec, evaluation gate, model and prompt changes as releases, quality measured in production |
| Clients the team cannot update (mobile, desktop, SDKs) | [Clients you cannot update](adaptations/clients.md): remote flags, a support window, forced update, a release train and staged rollout |
| Institutional site or landing page | See the profile below |
| Existing or legacy code, and agents with a limited context | [Evidence, existing code and the context budget](adaptations/evidence.md): three kinds of evidence with one tool each, an orientation file read before any tool, which tool at which moment, characterisation by traces before a slice changes behaviour, and unused code sorted into executed, not seen and no evidence |
| A team of people sharing the slices | [Teams: responsibility, capacity and relay](adaptations/teams.md): complexity and responsibility per card, repository profiles, dynamic expertise, cells of three with a relay, progress checks, a protected free margin and a speed or balance mode |
| Several teams changing the same pieces, environments and releases | [Shared pieces across teams](adaptations/shared-pieces.md): one owner per piece with a contract, change requests, trunk and feature flags, one release lane per piece, contract tests across boundaries, booked environments and integration windows, a freeze point for mutating requirements, a validated inventory with an expiry, and UX, front end and back end working in parallel against the mock and the API contract |
| Incidents, bugs, support, debt and retirements next to the MEVs | [Operations and continuous work](adaptations/operations.md): a run stream with reserved capacity, run classes, operable releases with signals and objectives, incidents, fix slices and hotfixes, debt paid by cost, retirement |
| Several AI agents working at the same time | [Several agents at once](adaptations/agents.md): claiming slices, isolation, builder and verifier roles, budgets, a permission table and handoffs |
| A team or organization that already uses Scrum, Kanban or SAFe | [Adopting TRACER](adaptations/adoption.md): mapping, a pilot MEV and spreading team by team |
| Many teams with MEVs that depend on each other | [A portfolio of teams](adaptations/portfolio.md): dependency cards and map, chained forecasts, one portfolio order with a WIP limit, joint planning, an escalation ladder, reserved platform capacity, notification rules and portfolio metrics |

### Profile: institutional site or landing page

A one-page site for a professional (a lawyer, a clinic, a studio) has no
stateful flows and no obvious business metric, so the method is easy to drop.
The profile keeps it, lighter:

| TRACER | On an institutional site |
| ------ | ------------------------ |
| MEV metric | The right person contacts by the right channel: calls, messages or form sends per audience |
| Audiences | Usually three or four: the person with an urgent need, the person comparing, the company or institution, the referred visitor who checks credentials |
| Critical flows | Contact in an emergency from a phone, in two taps; check who the professional is and what they have done; reach the page meant for one's own case |
| Client content | Inventoried and literal by default: in a professional's site, every claim is theirs to answer for |
| Slices | One section, or one audience's path, each one verified or declared not verified |
| Identity | A style from the catalog worn on a documented base, with its palette and type traced to the client's trade |
| Gates | All eleven; static quality and impact are small, never skipped; the removal gate is a search, never skipped when something is removed |

### Environments without the tooling

The method does not depend on its toolchain. When an agent works where some
of the tools are missing (a hosted design canvas, a chat agent, another
editor), it says which tools are missing and keeps the
method by hand: the contract, profiles, content inventory, empathy reviews,
flows and decision log are markdown, written in the repository or beside the
artifact; requirement links are kept by hand; the catalog is read from its
JSON files. What cannot be done by hand is the render check, and that becomes
a verification request to the person. When the host's own rules forbid
checking the render, they win, and the slice says so instead of claiming it
is done.

Every adaptation plugs into the same two points of TRACER: the moment to
switch work is the end of a slice, and the unit of work is the slice.

### Writing an adaptation

1. Name the context and the question TRACER leaves open there.
2. List the rules that answer it, and check each against the ten principles.
3. Map its vocabulary to TRACER's: what a slice, an MEV and a gate are called
   there.
4. Set the parameters for that context.
5. Keep it short: an adaptation documents only what it adds.

## 23. Templates

Ready-to-copy templates live in [`../templates`](../templates):

- [Expectation contract](../templates/expectation-contract.md)
- [Requirement with scenarios](../templates/requirement.md)
- [Architecture decision record](../templates/adr.md)
- [Slice](../templates/slice.md)
- [Scope change](../templates/scope-change.md)
- [Audience profile](../templates/audience-profile.md)
- [Empathy review](../templates/empathy-review.md)
- [Audience test](../templates/audience-test.md)
- [Critical flow](../templates/critical-flow.md)
- [Component floors](../templates/component-floors.md)
- [Anti-pattern catalog](../templates/anti-patterns.md)
- [Client content inventory](../templates/client-content.md)
- [Decision log](../templates/decision-log.md)
- [Verification request](../templates/verification-request.md)
- [Visual rubric](../templates/visual-rubric.md)
- [Panel persona card](../templates/panel-persona.md)
- [Panel report](../templates/panel-report.md)
- [Retrospective](../templates/retrospective.md)
- [Design system](../templates/design-system.md)
- [Team templates](../templates/team/)
- [Shared pieces templates](../templates/shared/)
- [Portfolio templates](../templates/portfolio/)
- [Operations templates](../templates/operations/)
- [Agent run](../templates/agents/agent-run.md)
- [Threat review](../templates/threat-review.md)
- [Evaluation set](../templates/eval-set.md)

Worked examples of every step are in the [examples book](examples/).
