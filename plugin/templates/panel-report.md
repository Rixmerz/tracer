# Panel report

Written to `docs/tracer/panels/<date>-<capability>.md` by `/tracer:panel`. A
pre-filter: it never replaces real users, and every finding in it is a
hypothesis until a real user or a measurement confirms it.

```markdown
Capability: · Slice or version: · Date: <YYYY-MM-DD> · Mode: <screen | developer>
Audience(s):
Built, not verified? <yes / no; the panel is never the verification>

## Personas
<one persona card per persona, from panel-persona.md, in the mode the audience uses>

## Reached and not reached (screen mode)
| Screen path | Width reached (px, or "not measured") | Not reached, and why |
| --- | --- | --- |

## Visual identity (screen mode, section 4b)
Every item is a finding or "reviewed, no finding". One theme row per theme the design system offers.
| Item | Finding, or "reviewed, no finding" | Personas (count: who) | Evidence (screenshot path, measure, quote) | Severity |
| --- | --- | --- | --- | --- |
| Theme luminosity: <light / dark / both, one row each> | | | | |
| Themes expected by the audience | | | | |
| Palette | | | | |
| Navigation pattern | | | | |
| Icons | | | | |
| Favicon, app icon, share image (section 6c) | | | | |
| Shapes | | | | |

## What is missing (section 4c)
| Expected option | Source (the persona's product, or the profile) | Personas (count: who) | Offered by the product? | Severity |
| --- | --- | --- | --- | --- |
| | | | | |

## Walked and not walked (developer mode)
| Artifact | Where it was walked (path or URL), or "not walked" | Not walked, and why |
| --- | --- | --- |
| README (time to first successful call) | | |
| Quickstart | | |
| OpenAPI or Swagger reference | | |
| CHANGELOG | | |
| Error messages | | |
| SDK or CLI help text | | |
| Code samples | | |
| The code | | |

## Measured (developer mode)
| Check | Command, and its exit code or count | Result | Not run, and why |
| --- | --- | --- | --- |
| Quickstart run | | seconds to first successful call | |
| OpenAPI validation | | valid, or the errors | |
| Spec against real responses (GET only) | | per endpoint: documented and real status; keys not in the schema | |
| Link check | | broken links; external links: "not checked" or the count | |

## Findings
Counts are how many personas hit a finding, with the evidence they gave.
Not a vote, never a score.

| Finding | Screen path, or artifact (developer mode) | Personas who hit it (count: who) | Evidence (measure, or quote of the think-aloud) | Severity | CORRECT line it breaks |
| --- | --- | --- | --- | --- | --- |
| | | | | blocks / confuses / polish | |

## Learning loop
Basic-expectation findings and where each went: spec CORRECT line, `floors.md`,
`anti-patterns.md` under its principle, rework of the slice. Otherwise: none.

## Not checked
What the panel did not reach or could not measure, and why. Always present,
even when the list is short.
```
