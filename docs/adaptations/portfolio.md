# Adaptation: a portfolio of teams

TRACER says how to build one MEV. The [teams adaptation](teams.md) says who
builds each card inside one team, and the [shared pieces
adaptation](shared-pieces.md) says how several teams change, test and
release the same piece. None of them says how many teams, each with its own
MEVs, plan, order and deliver work that depends on each other.

This adaptation answers that question: what crosses team lines above the
level of a piece. It keeps the ten principles and plugs into TRACER at the
same two points as every adaptation: the unit of work is the slice, and the
moment to change the rules is the end of a slice or sprint.

## 1. The problem

- **Invisible dependency chains.** Team A's MEV waits for team B, which
  waits for team C. Each piece is coordinated, but nobody sees the chain, so
  nobody sees its critical path.
- **Forecasts that do not propagate.** Each MEV forecasts alone. When C
  slips a week, A and B keep announcing their old dates.
- **Competing priorities.** Two outcome owners need the same team at the
  same time. Between two teams the technical leads settle it; between ten,
  every conflict becomes a negotiation and the loudest wins.
- **No shared rhythm.** Each team plans on its own calendar. A request sent
  the day after another team planned waits a full sprint before anyone reads
  it.
- **Escalation with one step.** "The two leads decide" works for two teams.
  It has no answer when three teams disagree, or when the leads cannot.
- **Platform teams as a bottleneck.** Pieces everyone uses (identity,
  payments, the design system, the data platform) receive requests from
  every team and have no rule for how much of their capacity is theirs.
- **Changes that reach people late.** A boundary changes version, a release
  lane moves, a team stops a slice. The teams that depend on it learn about
  it when their own test fails.
- **No view of the whole.** Each team's metrics are healthy while half the
  MEVs in the organization are blocked waiting on another team.

The root cause: **dependencies between teams are real work, but nobody holds
them as work.** Each team plans its own backlog, and what crosses team lines
is left to goodwill.

## 2. Principles of this adaptation

These add to the ten principles; they never replace them.

1. **A dependency is a card.** Work one team needs from another is a card in
   the providing team's backlog, with a date, never a conversation.
2. **One order for the portfolio.** When MEVs compete for the same team, one
   person orders them, in writing, before the teams plan.
3. **Forecasts are chained.** An MEV's date is never earlier than the dates
   of the cards it depends on.
4. **Reduce dependencies before managing them.** A dependency removed by
   moving a slice, a person or a piece's ownership beats one coordinated
   well.
5. **Platform capacity is reserved, not begged.** A platform team publishes
   how much of its capacity is for other teams, and spends it by the
   portfolio order.
6. **Bad news travels on a rule.** Who must hear about which change, and how
   fast, is written down before it happens.

## 3. Vocabulary

| Term | Meaning |
| --- | --- |
| **Portfolio** | All the MEVs in flight across the teams that share pieces, people or a release calendar |
| **Portfolio owner** | The person who orders the MEVs of the portfolio and settles priority conflicts |
| **Dependency card** | A card in the providing team's backlog for work another team's MEV needs; it carries the consuming MEV, the need-by date and the providing team's committed date |
| **Dependency map** | The graph of MEVs and dependency cards, with dates |
| **Critical path** | The longest chain of dependencies to an MEV's release; its delay is the MEV's delay |
| **Platform team** | A team whose pieces are used by most other teams |
| **Portfolio planning** | The joint planning session where teams commit to dependency cards |

## 4. The dependency map

Every MEV lists, before Ready, what it needs from other teams. Each need
becomes a dependency card in the providing team, with:

- the consuming MEV and its outcome owner;
- the **need-by date** (when the consumer's slice must start using it);
- the **committed date**, given by the providing team at planning, or
  `not committed`;
- the piece and the boundary touched (shared pieces adaptation, sections 4
  and 7).

The map is one page: MEVs as rows, dependency cards as links, each with its
two dates. It is updated at the end of every slice by whoever owns the card.

**Before managing a dependency, try to remove it**, in this order:

1. Move the slice so it no longer needs the other team (a stub, a smaller
   first version, a different flow).
2. Lend a person from the providing team to the consuming cell for the
   duration of the slice (teams adaptation, section 7).
3. Let the consuming team make the change itself, under a piece change
   request (shared pieces adaptation, section 4).
4. Only then, a dependency card in the providing team.

A dependency kept for more than two portfolio cycles is a sign that a piece
is owned by the wrong team; the portfolio review proposes the move.

## 5. Chained forecasts

An MEV's forecast ([method](../method.md), section 17) is computed from its own slices,
then pushed back by its dependencies:

```text
MEV date = max(own forecast, latest committed date on its critical path + integration time)
```

- A dependency card `not committed` makes the MEV date **unknown**, and it
  is published as unknown, not guessed.
- When a committed date moves, every MEV downstream is recomputed the same
  day, and its outcome owner is told (section 10).
- The critical path is shown on the map; slack on other paths is shown too,
  so teams know which cards can wait.

## 6. Portfolio order

The portfolio owner keeps one ordered list of the MEVs in flight. It is the
only tie-breaker when teams compete for capacity.

- The order is set at portfolio planning and changed only by the portfolio
  owner, in writing, with the reason.
- A team plans its own MEV and the dependency cards of other MEVs by that
  order. A card for a higher MEV comes before the team's own lower MEV.
- **Work in progress is limited at the portfolio level**: no more MEVs in
  flight than the teams can carry on their critical paths. A new MEV enters
  when one is released or stopped.
- Stopping an MEV releases its dependency cards; finished, validated work
  goes into the validated inventory (shared pieces adaptation, section 10).

The order is applied by the scope filter of the method: an MEV that does not
pass the filter is not ordered, it is out.

## 7. Portfolio planning

A joint session at a fixed rhythm, longer than a sprint (default: every six
weeks), with one technical lead and one outcome owner per team, the platform
teams and the portfolio owner.

1. **Order.** The portfolio owner presents the MEV order and what changed.
2. **Needs.** Each consuming team presents its new dependency cards, with
   need-by dates.
3. **Commit.** Each providing team answers each card: a committed date, a
   proposal to remove the dependency (section 4), or `not committed` with the
   reason.
4. **Map.** The map and the chained forecasts are recomputed in the session;
   critical paths are read out loud.
5. **Risks.** Each MEV whose date moved, or became unknown, is named, and its
   outcome owner decides: accept, cut scope, or escalate.

Between sessions, new dependency cards go through the weekly piece sync
(shared pieces adaptation, section 12); they never wait for the next
portfolio planning to be answered.

## 8. Escalation ladder

| Step | Who decides | When | Time limit |
| --- | --- | --- | --- |
| 1 | The technical leads of the teams involved | Any conflict over a card, a piece or a date | 2 working days |
| 2 | The outcome owners of the MEVs involved, with their leads | Step 1 did not agree, or the conflict is about behaviour, not code | 3 working days |
| 3 | The portfolio owner | Step 2 did not agree, or more than two teams are involved | At the next weekly sync |
| 4 | Whoever owns the priorities of all teams involved | The portfolio owner is a party, or the order itself is in dispute | Recorded as an exception |

Every escalation is written: the conflict, the options, the decision, the
reason. Silence at any step past its limit moves the conflict to the next
step on its own.

## 9. Platform teams

A platform team serves most other teams, so its rules are explicit:

- **Reserved capacity.** It publishes the share of its capacity for other
  teams' dependency cards (default: 40 %), spent in portfolio order. The
  rest is its own roadmap, which is itself an MEV in the portfolio.
- **Self-service first.** A request that repeats three times becomes a
  documented way for teams to do it themselves, under the piece contract.
- **Office hours.** A fixed slot each week where any team can ask, so
  questions do not become cards.
- **Saying no is allowed.** A card outside the reserved capacity is
  `not committed`, with the next date it could start, and the map shows it.

## 10. Notification rules

| Event | Who must hear | How fast |
| --- | --- | --- |
| A committed date on a dependency card moves | Every downstream outcome owner and lead | Same day |
| A boundary contract changes version | Every consumer team of that boundary | Before the change is merged |
| A release lane moves or is skipped | Every team with a change in that lane | Same day |
| An MEV is stopped or reordered | Every team with a dependency card for it | Same day |
| A dependency card becomes `not committed` | The consuming outcome owner and the portfolio owner | Same day |

The notice goes to one place every team reads (a channel or a board), with
the card and the new date; a private message does not count.

## 11. Cadence

| Event | When | Purpose |
| --- | --- | --- |
| Portfolio planning | Every 6 weeks | Section 7 |
| Portfolio sync | Weekly, 30 minutes, leads only | Critical paths, cards at risk, escalations at step 3 |
| Map update | End of every slice | Section 4 |
| Portfolio review | Every 6 weeks, after planning | Metrics, ownership moves, dependencies to remove |

## 12. Roles

| Role | Owns | Does not |
| --- | --- | --- |
| **Portfolio owner** | The MEV order, step 3 of the ladder, the portfolio WIP limit | Assign work inside a team, or set a team's committed date |
| **Technical lead** (per team) | Committing dates on dependency cards, keeping the map current | Accept a card above capacity without saying what moves |
| **Outcome owner** (per MEV) | Need-by dates, the decision when a forecast moves | Ask a providing team directly to skip the order |
| **Platform lead** | The reserved capacity, office hours, self-service | Spend reserved capacity out of order |

## 13. Metrics

| Metric | Shows |
| --- | --- |
| **MEVs blocked on another team**, count and days | How much of the portfolio is waiting |
| **Dependency wait**: need-by date to delivery, per providing team | Where the bottlenecks are |
| **Committed dates kept**, per team | Whether commitments are real |
| **Dependencies removed vs managed**, per cycle | Whether coupling is going down |
| **Forecast moves caused by other teams** | The cost of the chain |
| **Escalations per step and their time** | Whether the ladder works or everything climbs |
| **Platform reserved capacity used**, against published | Whether platform teams are overloaded or idle |

## 14. Edge cases

| Situation | Response |
| --- | --- |
| A dependency cycle (A waits for B, B waits for A) | Neither card is committed until a slice breaks it: one side builds against a stub of the other first. |
| A providing team commits and misses repeatedly | Its committed dates are forecast from its history, not its word, and the portfolio review looks at its capacity. |
| An MEV depends on a team outside the portfolio (another unit, a vendor) | The card lives in the consumer's backlog with an external owner and is always on the critical path until delivered. |
| The portfolio owner is also an outcome owner | Conflicts involving their own MEV go to step 4. |
| Teams are in different time zones | Portfolio planning is split into a written round (needs and answers) and a short live session. |
| A team is in every critical path | It is a platform team whether it is called one or not; apply section 9 and look at splitting ownership. |
| An urgent incident takes a providing team off its cards | Its committed dates move, notified by section 10; the order does not change unless the portfolio owner says so. |

## 15. Parameters

| Parameter | Default | Change it when |
| --- | --- | --- |
| Portfolio planning rhythm | Every 6 weeks | Fast-moving products: 4; regulated ones: a quarter |
| Platform reserved capacity | 40 % | Measure demand for two cycles, then set it |
| Portfolio WIP limit | One MEV per two teams | Teams with little coupling can carry more |
| Escalation limits | 2 / 3 days / next sync | Match the organization's decision speed |
| Integration time added to chained forecasts | One release lane | Pieces with joint tests need an integration window too |

## 16. Risks

- **Planning theatre.** A long planning session that commits nothing. Each
  card leaves the session committed, removed or `not committed`; nothing
  else.
- **The map as a second backlog.** The map is computed from the cards; it is
  never edited by hand.
- **The portfolio owner as a bottleneck.** Most conflicts must end at step 1
  or 2. If most reach step 3, the order is unclear; fix the order.
- **Managing what should be removed.** Coordination grows with every
  dependency. The metric of dependencies removed keeps this visible.

## 17. Templates

- [Dependency card](../../templates/portfolio/dependency-card.md)
- [Dependency map](../../templates/portfolio/dependency-map.md)
- [Portfolio order](../../templates/portfolio/portfolio-order.md)
- [Escalation record](../../templates/portfolio/escalation-record.md)
