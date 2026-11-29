# Panel report

Written to `docs/tracer/panels/<date>-<capability>.md` by `/tracer:panel`. A
pre-filter: it never replaces real users, and every finding in it is a
hypothesis until a real user or a measurement confirms it.

```markdown
Capability: · Slice or version: · Date: <YYYY-MM-DD>
Audience(s):
Built, not verified? <yes / no; the panel is never the verification>

## Personas
<one persona card per persona, from panel-persona.md>

## Reached and not reached
| Screen path | Width reached (px, or "not measured") | Not reached, and why |
| --- | --- | --- |

## Findings
Counts are how many personas hit a finding, with the evidence they gave.
Not a vote, never a score.

| Finding | Screen path | Personas who hit it (count: who) | Evidence (measure, or quote of the think-aloud) | Severity | CORRECT line it breaks |
| --- | --- | --- | --- | --- | --- |
| | | | | blocks / confuses / polish | |

## Learning loop
Basic-expectation findings and where each went: spec CORRECT line, `floors.md`,
`anti-patterns.md` under its principle, rework of the slice. Otherwise: none.

## Not checked
What the panel did not reach or could not measure, and why. Always present,
even when the list is short.
```
