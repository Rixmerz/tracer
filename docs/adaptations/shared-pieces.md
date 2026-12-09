# Adaptation: shared pieces across teams

TRACER says how to build one MEV, and the [teams adaptation](teams.md) says
who builds each card. Both assume the pieces a slice touches belong to the
team that builds it. In most organizations they do not: a service, a front
end or a database is owned by one team, that team is changing it, and other
teams need to change it too, for their own MEVs, on their own dates.

This adaptation answers how several teams change, test and release the same
pieces without blocking each other, and what happens to work when the
requirement moves under it. It keeps the ten principles and plugs into
TRACER at the same two points as every adaptation: the unit of work is the
slice, and the moment to change the rules is the end of a slice or sprint.

## 1. The problem

- **Concurrent change.** The owner team is changing the piece for its own
  work; another team needs to change it too. Branches pile up, conflicts
  appear late, and each team's tests ran against a version of the piece that
  never existed in production.
- **Uncoordinated deployments.** Each team deploys when its own work is
  ready. A deployment carries the other team's half-finished change with it,
  or overwrites it.
- **Uncoordinated releases.** Nobody owns the date a piece goes to
  production. One team's urgent fix waits behind another team's unvalidated
  feature, or ships with it.
- **Contended environments.** Every team wants the shared test environment at
  the same time. Tests fail because someone else deployed in the middle;
  hours are lost waiting for a turn or debugging someone else's change.
- **Tests across several pieces.** A flow crosses three services owned by
  three teams. To test it, all three must be on the right version in the same
  environment at the same moment, which almost never happens.
- **Validated but never released.** Work is built and validated, then the
  decision to release never comes: the requirement changed, priorities
  moved, or another team's piece is not ready. The work rots in a branch and
  is rebuilt later from scratch.
- **Requirements that mutate fast.** The requirement changes while the slice
  is being built, sometimes several times, and the changes reach the builder
  late and second-hand.
- **Sequential handoff chains.** UX designs, then the front-end team builds,
  then the back-end team builds, then someone integrates. Each step waits for
  the previous one, and each step discovers what the previous one missed.

The root cause is the same in all of them: **the piece, the environment and
the release date are shared, but nobody holds them as a shared resource with
rules.** Each team optimizes its own slice, and the cost lands on the
boundaries.

## 2. Principles of this adaptation

These add to the ten principles; they never replace them.

1. **Every piece has one owner team.** Ownership is not exclusivity: other
   teams may change it, under the owner's rules.
2. **Deploying is not releasing.** Code reaches production often and dark;
   a business decision turns it on. Principle 4 (every slice is deployable)
   holds because a slice can be deployed without being released.
3. **One trunk per piece.** All teams integrate into the piece's main branch
   continuously. No long-lived branch per team or per feature.
4. **Boundaries are contracts.** What crosses from one piece to another is
   written down and tested by both sides, so each team can test alone.
5. **A slice freezes when it is ready.** Requirements may change freely
   before the Definition of Ready; after it, a change is a new slice.
6. **Validated work has an expiry date.** It is released, kept dark with a
   date, or removed. It is never left undecided.
7. **Disciplines work on the same slice at the same time** against shared
   artifacts (the mock and the API contract), not in a relay.

## 3. Vocabulary

| Term | Definition |
| --- | --- |
| **Piece** | A deployable unit with one owner team: a service, a front end, a worker, a database schema, a shared library. |
| **Owner team** | The team that answers for a piece's integrity and holds its release lane. |
| **Contributing team** | A team that changes a piece it does not own, for its own MEV. |
| **Piece contract** | The owner's written rules for the piece: its spec, its boundaries, how others contribute, its release lane. |
| **Boundary contract** | What one piece offers another: an API, an event, a schema, a component's props. Versioned, and tested by consumer and provider. |
| **Feature flag** | A switch that keeps deployed code inactive until a release decision turns it on. Each one has an owner and a removal date. |
| **Release lane** | The single, scheduled path by which a piece reaches production, with one owner and a calendar. |
| **Integration window** | A scheduled slot in which several pieces are deployed together to run the flows that cross them. |
| **Freeze point** | The moment a slice passes its Definition of Ready; from then on, its requirements do not change inside it. |
| **Validated inventory** | Work that passed its gates and validation but is not released yet. |

## 4. The piece contract

Every shared piece has a contract, written and kept by its owner team
(template: [piece contract](../../templates/shared/piece-contract.md)). It
extends the [repository profile](../../templates/team/repository-profile.md)
of the teams adaptation with what other teams need to change it safely:

- **Spec:** where the piece's requirements live. A contributing team's
  change starts as a change to this spec (principle 3), reviewed by the
  owner before any code.
- **Boundaries:** every boundary contract the piece provides and consumes,
  with its version and its consumers.
- **How to contribute:** who reviews, how many reviewers by effective R (as
  in section 12 of the teams adaptation), the gates the piece runs, the flag
  convention.
- **Release lane:** the calendar, the owner, the cut-off before each release.
- **Environments:** how to get one (section 8).

### A change from another team

1. **Request.** The contributing team files a
   [piece change request](../../templates/shared/piece-change-request.md):
   what changes in the piece's spec, which boundaries it touches, its
   effective R (never below the piece's floor), the flag that will hide it
   and the release it aims for.
2. **Owner review of the spec, not of the code.** The owner team accepts,
   asks for changes or declines within an agreed time (default: two working
   days). Silence past that time is escalated to both technical leads, never
   taken as acceptance.
3. **Build.** The contributing team builds with its own capacity, in the
   piece's trunk, behind its flag, passing the piece's gates.
4. **Review.** The owner's cell reviews in its margin, as in the teams
   adaptation. The contributing team answers for the behaviour of its change;
   the owner answers for the integrity of the piece.
5. **Release.** The change rides the piece's release lane; the contributing
   team's outcome owner decides when its flag turns on.

### When the owner team is changing the same area

The owner publishes its **active areas**: the parts of the piece it is
changing in the current and next sprint. A request that touches an active
area is answered with one of:

| Answer | When | Then |
| --- | --- | --- |
| **Build on top** | The two changes are compatible | Both integrate into the trunk daily; the conflict surfaces in hours, not at release |
| **Sequence** | They are not, and one is more urgent | The later one waits for the first slice to merge; the wait is in the forecast of both MEVs |
| **Merge the work** | Both change the same behaviour | One slice, one spec change, held by one cell; the other team contributes to it |
| **Escalate** | The two outcome owners disagree on priority | Both outcome owners and both technical leads decide; the decision goes in the decision log |

Never two long-lived branches changing the same area.

## 5. Trunk and flags

All teams integrate into the piece's main branch at least daily. A slice
that is not ready to be seen lives behind a feature flag, not in a branch.

| Rule | Why |
| --- | --- |
| Branches live for less than two days | Conflicts surface while they are small |
| Every unreleased behaviour is behind a flag | The trunk is always deployable |
| Each flag has an owner, a team and a removal date | Flags left on forever become a second, untested product |
| Both states of a flag are tested | The release turns a tested path on, not an untested one |
| Removing the flag is a slice of its own, traced to the release | The removal gate (method, section 14) applies to it |
| Flags are never nested across teams | One team's release must not depend on another team's switch |

A change that cannot be hidden behind a flag (a destructive migration, a
breaking boundary change) uses **expand and contract**: add the new shape
next to the old one, move every consumer, then remove the old one in a later
slice. Each step is deployable on its own.

## 6. The release lane

Each piece has one release lane, held by its owner team (template:
[release lane](../../templates/shared/release-lane.md)).

- **A calendar.** A fixed rhythm (for example, every week on Tuesday), known
  to every contributing team. A cut-off before each release: what is not in
  the trunk and green at the cut-off waits for the next one.
- **Deploying is routine; releasing is a decision.** The lane deploys the
  trunk, with every unreleased flag off. Turning a flag on is a separate
  step, taken by the outcome owner of the work behind it, and it can happen
  on any day the piece is stable.
- **Hotfixes** take the same lane out of calendar, never a side branch. The
  hotfix lands in the trunk first, then is deployed.
- **Release notes per piece** list each change with its team, its flag and
  its state (dark, on, removed).
- **Pieces released together** are released in order of dependency:
  providers before consumers, behind flags, so no piece needs another to be
  released on the same minute.

This removes the two classic failures: a team's urgent fix waiting behind
another team's unvalidated feature (the feature is dark), and a deployment
carrying a half-finished change into production (it is dark too).

## 7. Boundaries and tests across pieces

A flow that crosses several pieces is still one
[critical flow](../../templates/critical-flow.md), but it declares the pieces
it crosses and the boundary contract at each crossing (template:
[cross-piece flow](../../templates/shared/cross-piece-flow.md)). It has one
**flow owner**: the team whose MEV depends on the flow.

Tests are split so that each team can test alone, and the expensive joint
test happens rarely and on schedule:

| Level | Who runs it | Where | What it proves |
| --- | --- | --- | --- |
| **Contract test, consumer side** | The consumer team, in its pipeline | Alone, against a stub generated from the contract | The consumer uses the boundary as written |
| **Contract test, provider side** | The provider team, in its pipeline, with every consumer's contract | Alone | The provider still honours every consumer; a breaking change fails the provider's build, not the consumer's release |
| **Flow test with stubs** | The flow owner | Alone, other pieces replaced by contract stubs | The flow's success and failure paths, with its *correct* criteria |
| **Joint flow test** | The flow owner, with the owner teams on call | An integration window (section 8) | The real pieces, on their released versions, together |

The contract-test gate is added to the gates of every piece that has a
boundary. A provider change that breaks a consumer contract does not merge;
it becomes a new version of the boundary, with expand and contract.

**Who answers for a red joint test:** the flow owner reproduces it with
stubs. If the stubs pass, the boundary contract is wrong or incomplete: the
two teams fix the contract first, then the code. If the stubs fail, the
failing piece's owner holds it.

## 8. Environments

A shared environment is a shared resource with rules, not a free-for-all.

1. **An ephemeral environment per slice, by default.** Each slice gets its
   own short-lived environment with its own piece and stubs or shared
   versions of the rest. Where the platform cannot provide one, the team says
   so in its piece contract and the cost of not having it is visible in the
   metrics (section 14).
2. **Shared environments are booked, not grabbed** (template:
   [environment booking](../../templates/shared/environment-booking.md)).
   Each booking names the team, the purpose, the pieces and versions
   deployed, and the slot. Nobody deploys into a booked slot that is not
   theirs.
3. **A shared environment is for proving, not for debugging.** A team comes
   to it with its flow already passing alone with stubs. Debugging happens in
   its own environment.
4. **Integration windows** are scheduled slots where the owners of the
   pieces a cross-piece flow needs deploy their released versions together
   and the flow owners run their joint tests. The calendar is agreed between
   technical leads, aligned with the release lanes.
5. **Shared test data is owned.** Each team uses its own data set or a
   prefix; nobody changes another team's data.
6. **What is deployed is always visible:** every shared environment shows,
   per piece, the version, the commit, the flags on and who deployed it.

## 9. Requirements that mutate

TRACER's scope filter (method, section 15) decides whether a change enters
the MEV. This section decides **when** a change may touch the work.

### The freeze point

| Moment | A requirement change… |
| --- | --- |
| Before the Definition of Ready | Enters the spec freely, through the filter. It costs nothing in code. |
| After the Definition of Ready, before done | Does not change the slice in flight. It becomes a new slice. The slice in flight is **finished** if its result is still useful, or **cancelled explicitly** by the outcome owner, recorded in the decision log with its hours as waste. |
| After done, before release | The work is dark behind its flag. The change becomes a new slice that builds on it, or the work is removed (section 10). |
| After release | A normal spec change through the filter. |

A change that arrives by chat, in a meeting or second-hand is not a change
until it is written as a spec change and the outcome owner confirms it. The
builder keeps working on the frozen version meanwhile.

### Making the slice small enough to survive

The faster requirements move, the smaller the slice must be: a slice that
lasts one day is rarely hit by a change. When the rework from mutated
requirements (section 14) goes over the rework threshold, the next planning
cuts slices smaller, and moves more effort into the mock (method, principle
10), where a change costs minutes.

### Requirements with several owners

When a requirement is shaped by several people (business, UX, a regulator,
another team), the expectation contract names **one** outcome owner who
consolidates them. The others feed the outcome owner; they never send
changes to builders directly.

## 10. The validated inventory

Validated work that is not released is inventory: it costs, it ages and it
can be lost. It is listed and reviewed on a fixed rhythm (template:
[validated inventory](../../templates/shared/validated-inventory.md)).

Each item carries the date it was validated, its flag, the decision it is
waiting for and who must take it. At each review, every item older than the
**inventory age limit** (default: four weeks) gets one decision:

| Decision | Then |
| --- | --- |
| **Release** | The outcome owner turns the flag on; the flag-removal slice is planned |
| **Keep dark, with a date** | A new date and the reason, in the decision log. Allowed once; the second time it must be released or removed |
| **Remove** | A removal slice takes the code and the flag out, with the removal gate. The hours count as waste and the reason goes to the retrospective |

Because the work was merged to the trunk behind a flag, keeping it costs
little: it does not rot in a branch, and when the decision comes it is one
switch, not a rebuild.

## 11. Parallel disciplines

The sequential chain (UX, then front end, then back end, then integration)
is replaced by **one vertical slice worked by every discipline at once**,
against two artifacts fixed before the build starts:

| Artifact | Fixed by | Used by |
| --- | --- | --- |
| **The validated mock** (principle 10) | UX, with the outcome owner and an audience test | Front end builds the screens; back end reads what data each screen needs |
| **The boundary contract** (for example, an OpenAPI document with examples) | Front end and back end together, in one session, from the mock | Front end builds against a stub generated from it; back end builds to it; contract tests check both |

Then:

1. **Contract session.** UX, front end and back end walk the mock together
   and write the boundary contract, including errors and empty states. This
   is part of the Definition of Ready of the slice.
2. **Build in parallel.** Front end against the stub, back end against the
   contract tests. Neither waits for the other.
3. **Join.** The stub is replaced by the real piece; the contract tests
   already guarantee the fit, so the join is short.
4. **A gap found while building** (a field the mock needs but the contract
   lacks) is a change to the contract, agreed by both sides the same day,
   never a private workaround.

When UX, front end and back end are different teams, the slice still has
one cell responsible for its delivery (teams adaptation, section 7), with
members lent from each team.

## 12. Cadence

| Event | When | Purpose |
| --- | --- | --- |
| Piece sync | Weekly, per shared piece | The owner publishes its active areas; contributing teams present their pending requests; conflicts are resolved by the table in section 4 |
| Contract session | Per slice that crosses a boundary, before Ready | Section 11 |
| Release lane | On its calendar | Section 6 |
| Integration window | On a calendar agreed between technical leads | Section 8 |
| Inventory review | Every two weeks | Section 10 |
| Flag review | Monthly | Flags past their removal date get a removal slice |

## 13. Roles

| Role | Owns | Does not |
| --- | --- | --- |
| **Piece owner** (the owner team's technical lead) | The piece contract, its release lane, answering change requests in time | Block a request by silence, or release a contributing team's flag |
| **Contributing team** | Its change request, its code, its flag, its contract tests | Merge into an active area without the owner's answer |
| **Flow owner** | A cross-piece flow, its stubs and its joint test | Ask an owner team to debug a flow that has not passed with stubs |
| **Environment steward** (one per shared environment) | Bookings, what is deployed, the integration windows | Let a team deploy outside its slot |
| **Outcome owner** | Consolidating requirements, the freeze point, turning flags on, inventory decisions | Send a requirement change directly to a builder |

One person may hold several roles; the piece owner and the environment
steward are often the same technical lead.

## 14. Metrics

| Metric | Shows |
| --- | --- |
| **Lead time from validated to released**, per piece | Whether releases are the bottleneck |
| **Validated inventory**: count, age and hours | How much built work waits; how old it is |
| **Waste**: hours of cancelled and removed work, with the reason | What mutating requirements and missed releases cost |
| **Rework from mutated requirements**, against the rework threshold | Whether slices are too big for how fast requirements move |
| **Change-request answer time**, per owner team | Whether owners block contributors |
| **Merge conflicts and branch age**, per piece | Whether trunk integration is real |
| **Environment wait** and **runs broken by someone else's deployment** | The cost of shared environments |
| **Joint tests that failed while stubs passed** | Contracts that are missing or wrong |
| **Flags past their removal date** | Debt from flags |

## 15. Edge cases

| Situation | Response |
| --- | --- |
| The owner team refuses all outside changes | The technical leads escalate to whoever owns both teams' priorities. Meanwhile, the contributing team's MEV forecast shows the dependency as a risk, with its date. |
| The owner team has no capacity to review | The review is in its margin (teams adaptation, section 9); if the margin is consumed, the request waits with its date visible, and planning reserves review capacity next sprint. |
| The platform has no feature flags | A configuration value per change, read at runtime, is enough to start. Building a flag service is out of scope of any MEV unless the filter lets it in. |
| A change cannot be hidden (a schema change, a removed endpoint) | Expand and contract (section 5), each step its own slice. |
| A boundary has no consumer tests yet | Before the first change to it, the consumer writes its contract test from today's behaviour (characterisation). Then the change. |
| A flow crosses a piece owned outside the organization (a vendor, a partner) | Its contract is the vendor's documentation, checked by a consumer test against its sandbox; the joint test uses the vendor's test environment in an integration window. |
| Two outcome owners need opposite behaviour from the same piece | It is not a technical conflict. Both outcome owners decide, with both technical leads; until then, neither change enters the active area. |
| Work was validated against a version of another piece that changed | The contract tests should have caught it. Add the missing case to the boundary contract, then re-validate. |
| The release is held by a single external approval (a change board) | The release lane's calendar follows the board; flags let teams turn work on between boards, if the board allows it. Record which. |
| A requirement changes three times in one slice | Stop the slice. The outcome owner writes the requirement down and confirms it before it is picked up again; the hours so far count as waste. |

## 16. Parameters

| Parameter | Default | Change it when |
| --- | --- | --- |
| Change-request answer time | 2 working days | The owner team is on a slower or faster rhythm |
| Branch lifetime | Under 2 days | Never longer for shared pieces |
| Release lane rhythm | Weekly | Pieces that change daily, or regulated ones |
| Inventory age limit | 4 weeks | Fast-moving products need less |
| Inventory review | Every 2 weeks | Tie it to the sprint |
| Flag removal date | 2 release lanes after the flag is turned on | Gradual rollouts need longer |
| Integration windows | Weekly | Fewer cross-piece flows need fewer |

## 17. Risks

- **Flags as a hiding place.** Work kept dark forever is the same waste as a
  forgotten branch. The inventory review and the flag review exist for this.
- **Contracts as bureaucracy.** A contract written and never tested is a
  document, not a contract. Every boundary contract has a test on both sides,
  or it is not counted.
- **The owner as gatekeeper.** Ownership turns into a veto if requests wait
  in silence. Answer time is measured and escalated.
- **Freezing as rigidity.** The freeze point does not stop change; it moves
  change to the next slice. Small slices keep that wait short.

## 18. Templates

- [Piece contract](../../templates/shared/piece-contract.md)
- [Piece change request](../../templates/shared/piece-change-request.md)
- [Release lane](../../templates/shared/release-lane.md)
- [Cross-piece flow](../../templates/shared/cross-piece-flow.md)
- [Environment booking](../../templates/shared/environment-booking.md)
- [Validated inventory](../../templates/shared/validated-inventory.md)
