# Example 7. A shared piece

The learning platform (example 2) needs learners to pay for premium courses.
Charging goes through the **payments service**, owned by the payments team,
which is in the middle of its own change: moving refunds to a new provider.
The learning team must change the payments service too. Its screens were
designed by UX, then had to wait for the front-end team, which waited for
the back end. This example runs the [shared pieces
adaptation](../adaptations/shared-pieces.md).

## The piece change request

```markdown
Request: PCR-12 · charge for a premium course
Piece: payments-service · owner team: payments
Contributing team: learning · outcome owner: learning PO · MEV: learning platform v2

Spec change:
- ADDED: PAY-40 "Charge a course purchase" with scenarios for card accepted, card declined, provider timeout

Boundaries touched: POST /charges: compatible (new optional field `product_kind`)
Active area touched? yes: refunds (owner slice PAY-S31, until 2026-12-20)
Effective R: max(3, payments floor 4) = 4 · reviewers: two
Flag: learning.premium-charge · flag owner: learning PO · removal date: 2 lanes after on
Target release: lane of 2026-12-16

Owner answer (by 2026-12-11): build on top
Reason: refunds change the refund path; charges only add a field. Both integrate daily.
```

## Parallel disciplines

The UX mock of the checkout was validated with three learners. Before
Ready, UX, front end and the payments back end held a contract session on
the mock and wrote `POST /charges` with its declined and timeout responses.
The front end built against a stub generated from it; the payments side
built to the contract. The learning team's consumer contract test now runs
in the payments pipeline: a later refunds change that renamed `status`
failed the payments build, not the learning release.

## Requirement change after the freeze point

Three days into the slice, sales asked for coupons. The slice was past its
Definition of Ready, so coupons became a new request through the scope
filter; the charge slice was finished as frozen.

## Environments and the joint test

The flow "learner buys a premium course" crosses three pieces (learning
front end, learning API, payments service). It passed with stubs in the
learning team's ephemeral environment, then ran once against the real
pieces in the Thursday integration window, booked by the steward of the
shared QA environment.

## Release and inventory

The charge code was deployed dark on the 16th lane. The learning PO turned
the flag on on the 18th, after the joint test. Two weeks later the
inventory review found a learning item, "gift a course", validated five
weeks before and waiting on a legal answer: the PO chose to remove it; its
removal slice took the code and its flag out, and 14 hours went to waste
with the reason recorded for the retrospective.

## Anti-patterns avoided

| Avoided | How |
| --- | --- |
| Two long-lived branches in the same area | Build on top, daily integration (section 4) |
| A deployment carrying unvalidated work | Dark behind a flag (sections 5 and 6) |
| Joint environment used to debug | Flow passed with stubs first (section 8) |
| Requirement changed mid-slice | Freeze point (section 9) |
| Validated work rotting in a branch | Inventory review (section 10) |
| UX → front → back relay | Contract session and parallel build (section 11) |
