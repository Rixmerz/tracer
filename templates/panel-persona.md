# Panel persona

One card per persona, written from `docs/tracer/audiences.md` before the run.
A persona is a person, not a trait: each card gives what matters for the
screens under test, and nothing invented to make the persona stand out.

Screen mode (the audience uses screens):

```markdown
Persona: <an invented first name, for the report>
Audience:
Role in the audience's work:
Age range, its source, and what it means for design: <for example: about 58 (source: audience profile, Age and its source), presbyopia, needs larger text and more contrast; no source, no age>
Digital familiarity: <concrete: uses banking apps daily, email only on the phone>
Products they already use, and the expectations they bring: <names or categories>
Device and context: <desk, phone on the move, shared screen; width used: <px>>
Patience and time: <how long they search before leaving; how urgent the visit is>
Goal, in their words: "<quote>"
Common conditions of the niche population: <presbyopia, colour vision deficiency, small screen, low bandwidth, or none>
Reading depth: <skimmer | meticulous | between> · Model: <haiku | sonnet | opus>
Effort (how it reads, not how smart it is): <screens to reach> · <measured items to take> · <think-aloud length>

Screens to reach:
```

Developer mode (the audience is developers or integrators: an API, SDK, CLI or
library; the card has no age or device, and no screens):

```markdown
Persona: <an invented first name, for the report>
Audience:
Role in the audience's work: <for example: backend engineer at a payments company; first integration; frontend developer>
Stack and language: <for example: Go services; Python scripts; a browser frontend in TypeScript>
Years building or integrating APIs: <number>
Deadline and patience: <how long they read before they give up; how close the deadline is>
Integration goal, in their words: "<quote>"
Tools they reach for first: <curl, an SDK, Postman, an AI agent through MCP or the OpenAPI spec>
Common conditions of the niche population: <for example: works on Windows, behind a corporate proxy, or none>
Reading depth: <skimmer | meticulous | between> · Model: <haiku | sonnet | opus>
Effort (how it reads, not how smart it is): <endpoints to walk> · <samples to run> · <think-aloud length>

Artifacts to walk: <README, quickstart, OpenAPI reference, CHANGELOG, error messages, SDK or CLI help, code samples, the code>
```
