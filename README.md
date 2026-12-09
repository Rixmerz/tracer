# TRACER

**A development method for building software with AI agents.**

Agree up front on the value the product must deliver, specify all of it, then
build it in thin slices that are already part of the final product.

## Why

AI agents build for what they are asked today, not for where the product is
going. A proof of concept gets a proof-of-concept architecture, and that code
is later thrown away or duplicated. Writing the whole spec and handing it over
in one go fixes that, but brings back waterfall.

TRACER separates two horizons:

- **Design** for the complete destination, so architecture is decided once.
- **Execute** in slices of 1 to 3 days on that final architecture, each one
  tested, traced and deployed as it lands.

The destination is the **Minimum Expected Value (MEV)**: the smallest scope
that delivers an outcome the business already expects, defined by a metric, a
target and a quality floor.

Agents also produce work that *looks* finished: green tests, a rendered
screen, and still a navbar without icons or a file picker that asks a
non-technical user for a CDN path. TRACER closes that last 10%:

- **See the product from the client's side.** Specs are written in two
  rounds: a base round for what is sought, and an empathy round that reads
  every capability through an audience profile and makes explicit what its
  users take for granted.
- **Done means correct, not just working.** Every capability has critical
  flows tested end to end through the interface, with success and failure
  paths, and every criterion states what *works* and what is *correct* for
  its audience. Slices are checked against component floors and a catalog of
  UI/UX anti-patterns by a verifier who did not build them.

## The acronym

- **T**raceable: every requirement is linked to code and tests.
- **R**equirement-complete: the MEV is fully specified before building.
- **A**rchitected for the destination: no temporary architecture.
- **C**ontinuously validated: every slice passes the validation gates.
- **E**xecuted in slices: 1 to 3 days each, each one deployable.
- **R**eleased at MEV: delivery happens when the expected value is verified.

## The phases

An MEV goes through six phases. Phases 0 and 1 happen once, phase 3 repeats
until every scenario is verified, and phase 4 runs alongside it.

- **Phase 0 · Expectation contract:** agree the metric, target, quality floor,
  audience profiles, validation window and validator, and name the sponsor.
- **Phase 1 · Complete spec:** write every requirement with its scenarios,
  read them through the audiences, add critical flows, fix the identity,
  build and validate the mock, and record the architecture decisions.
- **Phase 2 · Skeleton:** one flow, end to end, on the final architecture,
  deployed, with the test harness and the validation gates wired up.
- **Phase 3 · Tracer slices:** each slice turns a few requirements into tests,
  is implemented, passes the gates, and is linked to its specs and recorded.
- **Phase 4 · Scope control:** every new idea is a spec change before it is
  anything else, and it passes the scope filter.
- **Phase 5 · MEV release:** documentation and removal gates, migrations, the
  release, the validation window, the live check, and the exit decision.

The full handbook explains each phase, its exit criteria and the rules behind
them.

## Read next

- [The method](docs/method.md): the full handbook, from problem to templates.
- [Examples book](docs/examples/): a one-page site, a product slice, a team
  sprint, a retrospective, a scope change, the audience gate, a shared
  piece, a portfolio of teams, releases in steps with an incident,
  existing code with several agents and a pilot, worked with the templates.
- [Teams adaptation](docs/adaptations/teams.md): responsibility, capacity,
  cells of three with a relay, progress checks, free margin, speed and balance.
- [Shared pieces adaptation](docs/adaptations/shared-pieces.md): several teams
  changing the same pieces: piece contracts, trunk and flags, release lanes,
  contract tests, environments, the freeze point and the validated inventory.
- [Portfolio adaptation](docs/adaptations/portfolio.md): many teams whose MEVs
  depend on each other: dependency cards, chained forecasts, one portfolio
  order, joint planning, the escalation ladder and platform capacity.
- [Operations adaptation](docs/adaptations/operations.md): incidents, bugs,
  support, debt and retirements next to the MEVs, and releases that can be
  operated.
- [Evidence adaptation](docs/adaptations/evidence.md): starting on existing
  code with evidence instead of guesses, within an agent's context budget.
- [Agents adaptation](docs/adaptations/agents.md): several agents at once,
  with claims, isolation, budgets and permissions.
- [Adoption adaptation](docs/adaptations/adoption.md): bringing TRACER into a
  team that uses Scrum, Kanban or SAFe, starting with a pilot.
- [AI features](docs/adaptations/ai-features.md),
  [clients you cannot update](docs/adaptations/clients.md),
  [regulated domains](docs/adaptations/regulated.md) and
  [agencies](docs/adaptations/agency.md).
- [Templates](templates/): expectation contract, audience profile,
  audience test, requirement, architecture decision record, empathy review,
  critical flow, component floors, anti-pattern catalog, slice, scope change,
  design system, client content inventory, decision log, verification request,
  visual rubric, panel persona, panel report, retrospective, orientation, the
  [team templates](templates/team/) (card, responsibility rubric,
  repository profile, person, assignment, balance report) and the
  [shared pieces templates](templates/shared/) (piece contract, piece change
  request, release lane, cross-piece flow, environment booking, validated
  inventory) and the [portfolio templates](templates/portfolio/) (dependency
  card, dependency map, portfolio order, escalation record), the [operations templates](templates/operations/) (run
  card, service signals, incident review, deprecation notice), the
  [agent run](templates/agents/agent-run.md) and the
  [threat review](templates/threat-review.md) and the [evaluation set](templates/eval-set.md).

## License

[CC BY 4.0](LICENSE). Use it, adapt it, share it; credit the source.
