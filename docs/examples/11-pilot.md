# Example 11. Adopting TRACER with a pilot

A product area of four Scrum teams, a tracker and two-week sprints. The
head of engineering wants TRACER without stopping delivery. This example
runs the [adoption adaptation](../adaptations/adoption.md).

## Picking the pilot

| Candidate | Metric nameable | Owner decides | Typical | Chosen |
| --- | --- | --- | --- | --- |
| Rebuild search | Yes | No (three owners) | Yes | No |
| Price alerts | Yes: alerts that lead to a booking, 0 → 5 % | Yes | Yes | **Yes** |
| Fix the footer | No | Yes | No | No |

## Mapping

The team keeps its sprint, board and rituals. What changed:

- The product goal of the sprint became the MEV, with its contract.
- Backlog items became slices of 1 to 3 days with the slice template.
- Refinement applies the scope filter; Done became TRACER's Definition of
  Done; the gates run in the pipeline that exists, and two (audience test,
  panel) are done by hand and listed.

## What was measured

| | Last three goals (before) | Pilot |
| --- | --- | --- |
| Cycle time per item | 6 days | 2.4 days per slice |
| Items reopened after done | 22 % | 9 % |
| Escaped defects in the first month | 7 | 2 |
| Phases 0 and 1 | n/a | 6 days, more than planned (4) |

## Retrospective and next step

Keep: the contract and the critical flows. Change: phase 1 took longer;
the next team gets the empathy round with a person from the pilot. Stop:
the panel step by hand, until a tool exists. One more team joins next cycle;
the shared pieces adaptation is added when both teams touch the pricing
service.

## Anti-patterns avoided

| Avoided | How |
| --- | --- |
| TRACER on paper | Gates run were measured, not fields filled |
| Everything at once | No adaptation until its problem appeared |
| A pilot chosen to succeed | A typical MEV, not the easiest |
