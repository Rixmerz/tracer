# Adaptation: an agency serving several clients

A studio or agency builds MEVs for several clients at once, quotes before
it builds, and is paid per scope or per hour. TRACER's MEV fits a client
engagement well; this adaptation adds how to quote, how to share people
between clients, and how scope changes become money.

## 1. Principles

1. **Quote the MEV in slices.** The price comes from the slice plan, not
   from a guess of the whole.
2. **Capacity is reserved per client,** in writing, before the sprint.
3. **A scope change has a price** before it is accepted.

## 2. Quoting

1. Phases 0 and 1 (contract and spec) are a paid engagement of their own:
   their output is the slice plan.
2. The quote is the slice count times the team's measured cost per slice,
   as a range (method, section 17): the likely and the safe price.
3. The contract with the client states the MEV metric, the cut, the quality
   floor, what happens when the forecast moves (section 4), and the
   validation window.

## 3. Capacity

- Each client gets a reserved share of each person's week; the free margin
  (teams adaptation, section 9) is kept per person, not per client.
- People switch clients only at a slice boundary.
- Time is recorded per slice, so the cost per slice stays measured.

## 4. Scope changes

The scope filter (method, section 15) adds a price: a change that moves the
metric and is large enters by swapping a *Should* of the same size at no
cost, or by a written change order with its slices and price. Nothing
enters on a call.

## 5. Handover

At the end, the client gets the repository, the spec set, the decision log,
the orientation file (evidence adaptation, section 4), the runbooks
(operations adaptation, section 5) and access to everything in its name.
Credentials created by the agency are rotated.

## 6. Edge cases

| Situation | Response |
| --- | --- |
| The client wants a fixed price | Fix the price for the cut; the *Shoulds* are the buffer; agree in advance what leaves first |
| Two clients need the same person in the same week | The reservation decides; a change is agreed with both account owners, in writing |
| The client's content is late | The slices that need it wait; the forecast moves; the contract says who pays for idle reserved capacity |
