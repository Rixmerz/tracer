# Audience profile

One per audience. A learning platform has at least two: learners and
administrators.

```markdown
Audience:
Who they are:
What they are trying to get done:
What they know:
What they do not know: <for example: CDN, UUID, endpoint, file path>
Their words: <labels and terms the interface must use>
Context: <devices, frequency, connection, time pressure>
Urgency: <how fast they need an answer, and what happens if they wait>
In five seconds they look for: <the one thing that decides whether they stay>
Accessibility needs: <default WCAG 2.2 AA, plus anything specific>
Must never see: <internal ids, storage keys, paths, stack traces, jargon>
Discretion: <what the product must never reveal to someone else who sees this person's phone or screen (a partner, an employer, a child): the icon, the saved name, notification text, page titles. "none" only after asking; always ask for violence, health, debt, legal, sexuality, addiction>
Age and its source: <range, and where it comes from (the Representatives, a survey with its citation, the client's own data). No source: "not known", and no card states an age>
Product genre and the conventions they bring from it:
Expected themes: <light, dark or both: what this audience and genre expect, and the source of that expectation (the Representatives' words, a cited survey, the client's materials). No source: "not known". The theme is then chosen in design-system.md, which records each theme offered against this line>
Expected navigation and options: <what they expect to find that the product may not offer (a collapsible sidebar, a text-size control, a shortcut). Source as above>

Surface they use: <screens; or, for developers and integrators: API, SDK, CLI or library. Chooses the panel's mode>
Time to first successful call: <developers and integrators only: minutes they allow; the panel's question 1 measures against it>
Representatives: <3-5 real people from this audience, not the sponsor>
Identity guideline: <palette, type, tone, motion, once variants are chosen>
```

Light mode, for a small product such as a one-page site: one line per field
is enough, but the profiles are still written before the first mock, and the
mock is still read through them (`/tracer:empathy`). A site for a lawyer has
at least the person in an emergency, the person comparing, the company and
the visitor who was referred.
