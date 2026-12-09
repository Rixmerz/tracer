# Example 8. A portfolio of teams

Five teams share a learning company's platform: **learning**, **payments**,
**identity** (a platform team), **mobile** and **data**. Three MEVs are in
flight: premium courses (learning, example 7), company accounts (identity
and learning) and the mobile app's offline mode (mobile). This example runs
the [portfolio adaptation](../adaptations/portfolio.md).

## Portfolio order

```markdown
Portfolio order · cycle 4 · owner: head of product · date: 2027-01-11
WIP limit: 3 MEVs · in flight: 3

| Rank | MEV | Outcome owner | Teams involved | State |
| 1 | Premium courses | learning PO | learning, payments | in flight |
| 2 | Company accounts | identity PO | identity, learning, data | in flight |
| 3 | Offline mode | mobile PO | mobile, learning, identity | in flight |

Waiting to enter: learning paths for teams · enters when premium courses is released
Platform reserved capacity: identity · 40 % · used last cycle 55 % (over: see review)
```

## Dependencies, before and after removal

Offline mode needed three cards. At planning, two were removed:

- **Learning: a sync endpoint.** Removed by lending: a learning developer
  joins the mobile cell for two slices.
- **Data: offline usage events.** Removed by moving the slice: the first
  version queues events on the device and sends them through the existing
  endpoint.
- **Identity: long-lived refresh tokens.** Kept, as a dependency card.

```markdown
Card: ID-88 · refresh tokens valid for 30 days on mobile
Providing team: identity · lead: identity TL
Consuming MEV: offline mode · outcome owner: mobile PO · portfolio rank: 3
Piece and boundary: identity-service · POST /token · change request: none (owner builds)

Need-by date: 2027-02-01
Committed date: 2027-02-08
Removal tried: stub (only for development; the real app needs the token) · lend a person (identity has none free) · not possible
Done when: the mobile contract test for a 30-day refresh passes against the identity trunk
```

## The chained forecast

```markdown
| Rank | MEV | Own forecast | Depends on | Chained date | Critical path |
| 2 | Company accounts | 2027-02-12 | ID-81 · identity · 2027-02-05 | 2027-02-12 | ID-81 → learning seats |
| 3 | Offline mode | 2027-02-10 | ID-88 · identity · 2027-02-08 | 2027-02-15 | ID-88 → mobile login slice |
```

Offline mode's own forecast was the 10th; the chained date is the 15th
(the 8th plus one weekly release lane). The mobile PO saw it at planning,
not in February.

## A date moves

On 2027-01-27 identity moves ID-81 to 2027-02-12: a security review found
work in it. The identity lead posts it on the portfolio board the same day.
Company accounts is recomputed to the 19th; ID-88 sits behind ID-81 in
identity's capacity, so it moves to the 15th and offline mode to the 22nd.

The mobile PO and the identity PO both want identity's capacity first. The
leads cannot agree in two days (step 1); the two POs cannot either (step 2).
At the weekly sync the portfolio owner applies the order: company accounts
ranks above offline mode, so ID-81 goes first.

```markdown
Escalation: ESC-7 · opened 2027-01-27 · step 3
Conflict: identity capacity, ID-81 vs ID-88
Teams: identity, mobile, learning · MEVs: company accounts (2), offline mode (3)

Options:
1. ID-81 first · cost: offline mode waits one more week
2. ID-88 first · cost: company accounts misses the sales launch on the 19th

Decision: option 1 · by: portfolio owner, step 3 · date: 2027-02-01
Reason: the order holds; offline mode has no external date. The mobile PO cuts
the first offline release to reading only, which needs no refresh beyond 7 days.
Notified: portfolio board, 2027-02-01
```

The cut removed ID-88 from offline mode's first release; it stays in
identity's backlog for the second one.

## Portfolio review

Identity used 55 % of its capacity for other teams against 40 % published,
and sat on two of three critical paths. The review set its reserved
capacity at 50 % for the next cycle and turned its most repeated request,
"new client for an app", into self-service under the identity piece
contract.

## Anti-patterns avoided

| Avoided | How |
| --- | --- |
| A dependency discovered when the test fails | Dependency cards before Ready (section 4) |
| Coordinating what could be removed | Lending and moving slices first (section 4) |
| Forecasts that ignore other teams | Chained dates (section 5) |
| The loudest PO wins | One portfolio order (section 6) and the ladder (section 8) |
| Teams learning of a moved date from a failure | Notification rules (section 10) |
| An overloaded platform team nobody measures | Reserved capacity and the review (sections 9 and 13) |
