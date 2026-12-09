# Example 10. Existing code with several agents

A booking back office, eight years old, no specs, one test file. The MEV:
agents can cancel a booking and refund it without calling the provider by
phone (metric: refunds handled in the tool, from 20 % to 80 %). Three agents
will work on it at once. This example runs the [evidence
adaptation](../adaptations/evidence.md) and the [agents
adaptation](../adaptations/agents.md).

## Orientation and evidence

The first agent writes the orientation file from tool results only:

```markdown
Describes: 4f1a9c2 on 2027-03-01
Evidence: index 2027-03-01 · traces 2027-03-01, cancel flow in staging · structure 2027-03-01

## What it is
Back office for travel agents: search, change and cancel bookings.

## Run and test
- Test: ./gradlew test · 40 s · 3 failures already there (DateUtilsTest x3)

## Risky areas
- BookingService.cancel: 600 lines, complexity 48, called from 4 places
- Refunds: unknown; no trace reached RefundGateway
```

The cancel flow was traced end to end; refunds were not, so its specs are
marked **unknown** and a trace with a test booking is the first slice.

## Characterise, then change

```markdown
#### Scenario: cancel a confirmed booking (today's behaviour)
- WHEN an agent cancels a confirmed booking
- THEN the booking is CANCELLED and no refund is created
- Marked: wrong (the MEV changes it)
```

A characterisation test pins this. The MEV is written as a delta:
MODIFIED "cancel a confirmed booking", ADDED "refund to the original payment".

## Three agents, three claims

```markdown
Slice: BO-S3 · claimed by: agent A · responsible: dev 1
Areas: RefundGateway, refunds spec · expires 2027-03-05
Working copy: own worktree · environment: own database
Model: cheapest that passes · budget: 2 M tokens · retries: 2
Needs OK: deploy to staging · migration of refund table
```

Agent B claimed the cancellation screen (front end, against the mock and
the contract); agent C, the verifier, claimed nothing to build. An agent
that wanted `BookingService.cancel` while A held it waited: both slices
touched it, so they ran in sequence.

Agent A hit its budget halfway, stopped, and recorded the state: gateway
client done, failing check `RefundGatewayTest.timeout`. Dev 1 raised the
budget once; the slice closed the next day.

## Unused code

`LegacyRefundJob` looked dead. Traces covered its scheduler's entry points
for two weeks and it never ran: **not seen**, a removal candidate. It left
in a slice of its own with a spec change. `PhoneRefundHelper` had **no
evidence** (nothing reached its file) and stayed.

## Anti-patterns avoided

| Avoided | How |
| --- | --- |
| Changing code from a guess | Orientation from tool results, traces before specs |
| Fixing wrong behaviour silently | Characterisation marked "wrong", changed through a spec delta |
| Two agents in the same file | Claims with areas, run in sequence |
| A run with no limit | Budget and retries set before, state recorded on stop |
| Deleting code that is still called | Three groups: executed, not seen, no evidence |
