# Example 9. Releasing in steps, an incident and a moving MEV

The premium courses MEV (examples 7 and 8) is half built when sales wants
it live for corporate customers first, a charge fails in production, and
the requirements keep changing. This example runs [partial
releases](../method.md) (phase 5), the [operations
adaptation](../adaptations/operations.md) and the rule for changes that
never stop (method, section 15).

## Releasing in steps

The MEV has three capabilities: buy a course, refunds, and gift a course.
Buy a course has all its critical flows passing; refunds does not yet.

```markdown
Release step 1 · group: corporate customers (12 % of traffic) · 2027-02-02
Capabilities on: buy a course · flag: learning.premium-charge (group rule)
Critical flows complete: purchase OK, card declined, provider timeout, no permission
Signals: purchase success 99.5 % / 28 days · p95 < 800 ms · alert owner: learning on-call
MEV metric recorded: event course_purchased · first value seen 2027-02-02
Rollback: flag off for the group
Widen when: objectives hold for 7 days
```

Refunds stays dark. The validation window starts for corporate customers;
the rest of the MEV keeps building.

## The incident

On 2027-02-05 purchase success drops to 91 %. The on-call developer
declares severity 2, turns the flag off for the group (harm stopped in 6
minutes) and leaves slice PC-S14 recorded: tests written, handler half
done, branch `pc-s14-refund-reason`.

```markdown
Card: RUN-31 · charges fail when the provider answers 202
Class: incident → fix slice
Evidence: alert purchase-success · traces of 40 failed purchases
Spec change: MODIFIED PAY-40 · ADDED scenario "provider accepts asynchronously"
Failing test: charge_accepted_async_marks_pending
Siblings searched: refunds client, same status handling · one more found, fixed in the same slice
Release: trunk → hotfix path of the payments lane · flag back on after live check
```

The review found the cause: the provider's sandbox never returns 202. The
changes: a contract test with 202, a catalog entry "async answers not
covered", and a weekly synthetic purchase against production.

## A security scenario

The threat review of gift a course found that the gift link carried the
buyer's e-mail. The field was classified as personal, removed from the
link, and an abuse scenario was added: "a person who receives a forwarded
link cannot see who bought it".

## When the MEV moves

Over three weeks the spec churn was 9, 11 and 14 requirements per week on a
remaining scope of 30. Sales then asked for subscriptions instead of
per-course purchases, which changes the metric. The outcome owner reopened
the contract: the metric became monthly paying learners; buy a course and
refunds stayed (they serve subscriptions); gift a course went to the
validated inventory with a four-week limit. The slice plan dropped from 24
to 19 slices and the forecast was recomputed.

## Anti-patterns avoided

| Avoided | How |
| --- | --- |
| Waiting for the whole MEV to release anything | Release in steps, complete critical flows only |
| A release nobody can operate | Signals, objective, alert owner, runbook before step 1 |
| Fixing the incident first and the harm later | Flag off first |
| A hotfix outside the trunk | Fix slice through the lane's hotfix path |
| Absorbing a moving MEV slice by slice | Spec churn threshold and a reopened contract |
| Personal data in a link | Threat review and data classification |
