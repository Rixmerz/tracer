# Adaptation: operations and continuous work

TRACER says how to build an MEV and ends at the validation window. A team's
week does not: incidents, bugs, support requests, security patches,
dependency upgrades, technical debt and features to retire take a large
share of its time, and none of them is an MEV. This adaptation answers how
that work is sized, ordered, interrupted, built and closed with the same
discipline as an MEV, and what a release must leave behind so it can be run.

It keeps the ten principles and plugs into TRACER at the same two points as
every adaptation: the unit of work is the slice, and the moment to change
the rules is the end of a slice or sprint.

## 1. The problem

- **Invisible work.** Bugs, support and patches are done "between" slices.
  Forecasts miss, and nobody sees where the time went.
- **Incidents that break everything.** An outage pulls people out of slices
  in the middle; the slice is left half done and the incident is fixed
  without a spec, a test or a trace.
- **Releases nobody can operate.** The MEV is released without signals:
  nobody knows it failed until a user says so, and the metric of the MEV
  cannot be measured because nothing records it.
- **Hotfixes outside the method.** A fix goes straight to production from a
  branch, skips the gates and diverges from the trunk.
- **Debt with no owner.** Technical debt is listed, never paid, or paid
  inside unrelated slices where it cannot be reviewed.
- **Features that never die.** Unused features stay forever, because
  retiring one is nobody's work.

## 2. Principles of this adaptation

1. **All work is a card.** Run work is planned and measured like change
   work, in its own stream.
2. **A release can be operated.** An MEV is not released until its signals
   exist and its metric is recorded.
3. **Incidents preempt; everything else waits for the slice boundary.**
4. **A fix is a slice.** Smaller and faster, but with a spec change, a test
   and a trace.
5. **Debt is paid in its own slices,** justified by what it costs.

## 3. Two streams

| Stream | Holds | Ordered by |
| --- | --- | --- |
| **Change** | MEVs and their slices | The MEV order (portfolio adaptation, section 6) |
| **Run** | Incidents, bugs, support, security patches, upgrades, debt, retirements | The run classes (section 4) |

Each team publishes the share of its capacity for the run stream (default:
20 %, measured, then set). It is separate from the free margin of the teams
adaptation: the margin absorbs the unexpected inside slices; the run stream
is expected work. When run work exceeds its share two sprints in a row, the
forecasts of the change stream are recomputed with the real share, and the
cause is reviewed (section 11).

## 4. Run classes

| Class | Examples | Response |
| --- | --- | --- |
| **Incident** | Production down or degraded, data at risk, a security breach | Preempts any slice now (section 6) |
| **Expedite** | A bug that blocks users with no workaround, a vulnerability with a known exploit | Next slice boundary, ahead of the change stream |
| **Scheduled** | Bugs with a workaround, upgrades, patches without exploit, support changes | Within the run share, by age and impact |
| **Debt** | Code that slows or endangers future slices | Section 8 |
| **Retirement** | Features or pieces with no use | Section 9 |

Every run card names its class, its evidence (an alert, a report, a scan)
and, except incidents, the spec it will change.

## 5. Operable by default

Added to the Definition of Done of any slice that adds or changes a
critical flow, and to the MEV release:

- **Signals.** Each critical flow has a production signal: its success rate
  and latency, and an alert with an owner when it falls below its objective.
- **Objective.** Each critical flow states a service level objective (for
  example: 99.5 % of purchases succeed, measured over 28 days). The
  objective is part of the spec, agreed by the outcome owner.
- **Metric recorded.** The MEV's metric (method, section 8.1) is recorded in
  production from the first release, so the validation window can be
  measured. A metric that cannot be measured blocks the release.
- **Runbook.** For each alert: what it means, the first check, how to roll
  back or turn the flag off, and who to call.
- **Rollback.** Every release states how it is undone: flag off, previous
  version, or migration rollback (method, phase 5).
- **Backups that restore.** Data the release creates or changes is backed
  up, and a restore was tested on a copy, with its time measured, before
  the first release and again on a schedule (default: every quarter). The
  objectives for data lost and time to recover are written with the
  service objectives.
- **People ready.** Before a release reaches users, support knows what
  changed and how to answer, help content is updated, internal users who
  operate it were shown, and users get a note in their words when the
  change affects what they do.

## 6. Incidents

1. **Declare.** Whoever sees it declares it in the shared channel, with a
   severity. One person leads it.
2. **Stop the harm first.** Turn the flag off, roll back, or redirect. Fixing
   the cause comes later.
3. **Slices in flight.** The people pulled into the incident leave their
   slice in a recorded state (what is done, what is not, the branch). The
   slice resumes or is replanned at the next boundary; it is never closed by
   the incident.
4. **The fix** follows section 7.
5. **Review** within five working days ([template](../../templates/operations/incident-review.md)):
   timeline, cause, why the gates did not catch it, and what changes: a
   catalog entry, a test, a signal or a gate. Blameless: it names causes, not
   culprits.

The error budget of an objective (what the objective allows to fail) sets
the pace: while a flow's budget is spent, its team's next slices go to its
reliability before new features on that flow.

## 7. Fix slices and hotfixes

A fix is a slice with a short path:

- **Spec first, one line:** the scenario that was wrong or missing, as a
  MODIFIED or ADDED requirement.
- **Failing test first:** the test reproduces the bug, then passes.
- **Same gates,** run on the fix alone. No gate is skipped; the slow ones
  (full critical flows) may run right after release, with the release held
  dark when a flag allows it.
- **Trunk first.** The fix enters the trunk, then is deployed from it. A
  hotfix out of calendar uses the release lane's hotfix path (shared pieces
  adaptation, section 6), never a branch that is not merged back.
- **Siblings.** The same bug is searched in similar code before the fix
  closes.

## 8. Technical debt

Debt is a card with three fields: **what it is**, **what it costs** (hours
lost per slice, incidents, a risk) with evidence, and **what paying it
removes**. It is paid:

- in its own slice, never inside a feature slice where it hides from review;
- when its cost is measured, ordered by cost over size;
- out of the run share, or by the portfolio owner as part of an MEV when it
  blocks one.

Debt without measurable cost stays a note; it is not ordered.

## 9. Retirement

A feature or piece is retired when the exit decision says so (method,
section 8.6), when use falls below a threshold, or when its cost exceeds
its value. Retirement is a small MEV of its own:

1. **Deprecation notice** ([template](../../templates/operations/deprecation-notice.md))
   to users and consumer teams, with a date and an alternative.
2. **Measure use** until the date; contact the remaining users.
3. **Turn it off** behind a flag; keep it off one release lane.
4. **Remove** the code, specs and data in removal slices that pass the
   removal gate.

## 10. Security patches and upgrades

- Dependency and secret scanners (method, static quality gate) produce run
  cards; their class follows section 4.
- Upgrades are kept small and continuous: one dependency, or one major
  version, per slice.
- A leaked secret is an incident: revoke and rotate first, then remove.

## 11. Cadence

| Event | When | Purpose |
| --- | --- | --- |
| Run triage | Daily, 15 minutes | Classify new run cards |
| Signal review | Weekly | Objectives, budgets, noisy alerts |
| Incident review | Within 5 working days of each incident | Section 6 |
| Debt and retirement review | Every planning | Order debt cards by cost; pick retirements |

## 12. Metrics

| Metric | Shows |
| --- | --- |
| Run share used vs published | Whether forecasts use the real capacity |
| Time to restore, per severity | How fast harm stops |
| Incidents whose cause a gate should have caught | Which gate to strengthen |
| Objectives met, error budget left | Reliability per flow |
| Bug age by class | Whether scheduled work is starving |
| Escaped defects per MEV | Quality of change work |
| Debt cost paid vs added | Whether debt is going down |

## 13. Edge cases

| Situation | Response |
| --- | --- |
| A bug is really a missing requirement | It is a spec change through the scope filter, not a run card |
| An incident needs a person who is in a protected atomic slice | The incident wins; the slice records its state |
| Nobody owns an alert | The alert is removed or given an owner in the signal review; an alert without owner is noise |
| Support asks for a change for one customer | A run card only if it fits a spec; otherwise a scope request |
| A restore was never tested | It is an expedite run card; until it passes, the objective for data lost is unknown and published as such |
| The platform has no monitoring yet | The first MEV includes building the signals of its critical flows; until then, a synthetic check of each flow |

## 14. Templates

- [Run card](../../templates/operations/run-card.md)
- [Service signals](../../templates/operations/service-signals.md)
- [Incident review](../../templates/operations/incident-review.md)
- [Deprecation notice](../../templates/operations/deprecation-notice.md)
