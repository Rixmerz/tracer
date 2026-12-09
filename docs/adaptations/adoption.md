# Adaptation: adopting TRACER

TRACER is written as if a team started with it. Most teams already work
with a framework (Scrum, Kanban, SAFe), a tracker and their own rituals.
This adaptation answers how to bring TRACER in without stopping delivery,
and how it maps to what is already there.

## 1. Principles of this adaptation

1. **Start with one MEV, not the organization.** A pilot proves it on real
   work before anyone else changes.
2. **Map, do not rename.** TRACER keeps the team's tracker, sprint and
   rituals; it changes what a card must carry and when it is done.
3. **The ten principles come whole.** A pilot may skip adaptations, never a
   principle.

## 2. Mapping

| TRACER | Scrum | Kanban | SAFe |
| --- | --- | --- | --- |
| MEV | Product goal or release goal | A class of service with an outcome | Feature or epic with a benefit hypothesis |
| Slice | Backlog item fitting in 1-3 days | Card | Story |
| Expectation contract | Product goal with a metric | Policy of the board | Lean business case |
| Definition of Ready and Done | Same names, TRACER's content | Pull policies | Same names |
| Scope filter | Backlog refinement with a rule | Replenishment with a rule | WSJF, with the MEV metric as value |
| Portfolio planning | Not in Scrum | Not in Kanban | PI planning |
| Gates | Part of Done | Part of the exit policy | Built-in quality |

## 3. The pilot

1. **Pick one MEV** with a nameable metric, an owner who will decide, and a
   team of up to about seven people. Not the most urgent, not the least.
2. **Write the contract and the spec** (phases 0 and 1); expect them to take
   longer the first time.
3. **Run the gates that the tooling allows;** the missing ones are done by
   hand (method, environments without the tooling) and listed.
4. **Measure from the first slice:** cycle time, rework, escaped defects,
   and the team's previous numbers for comparison.
5. **Retrospective at the end** (method, section 19, outcome review, and the [retrospective template](../../templates/retrospective.md)): keep, change or
   stop, with evidence.

## 4. Spreading

- One team per cycle joins, helped by a person from the pilot.
- Adaptations are added when their problem appears: teams when people share
  slices, shared pieces when teams share pieces, portfolio when MEVs depend
  on each other, operations when run work is invisible.
- The organization keeps one copy of the parameters it changed, with the
  reason, so teams do not drift apart.

## 5. Risks

- **TRACER on paper.** Cards get the fields, gates are skipped. Measure the
  gates run, not the fields filled.
- **Everything at once.** All adaptations from day one bury the pilot.
- **A pilot chosen to succeed.** An easy MEV proves nothing; pick a typical
  one.
