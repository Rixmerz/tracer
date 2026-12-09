# Adaptation: several agents at once

TRACER is built for AI agents, but its rules speak of "the agent" in one
slice. In practice several agents run at the same time: one per slice, a
verifier apart from the builder, agents of different people on the same
repository. This adaptation answers how they share the work without
colliding, how much they may spend, and what they may do without a person.

It keeps the ten principles and plugs into TRACER at the same two points as
every adaptation: the unit of work is the slice, and the moment to change
the rules is the end of a slice or sprint.

## 1. The problem

- **Collisions.** Two agents change the same files or the same spec in
  parallel; one overwrites the other, or both pass their gates and fail
  together.
- **Shared state.** Agents share a working copy, a database, a port or a
  test environment, and break each other's runs.
- **Unbounded cost.** An agent loops, retries or reads without limit; the
  bill arrives after.
- **Actions without a person.** An agent deploys, migrates data, deletes or
  sends something outside because nothing said it could not.
- **Summaries instead of facts.** A coordinating agent accepts another
  agent's report that work is done.

## 2. Principles of this adaptation

1. **One slice, one builder.** A slice is claimed by one agent at a time; a
   claim is visible to everyone.
2. **Isolated by default.** Each agent works in its own copy, environment
   and data.
3. **Budgets are set before the run,** never discovered after.
4. **Irreversible actions belong to people.**
5. **Facts over reports.** Work is accepted by the gates and the repository
   state, never by an agent's summary.

## 3. Claiming slices

- A slice is **claimed** on the board before any agent starts it, with the
  agent, the person responsible and the files or areas it expects to touch.
- Two slices whose areas overlap do not run at the same time; the second
  waits, or the slices are recut.
- A slice that touches a spec claims the spec too. Spec changes are merged
  one at a time.
- A claim expires (default: the slice's size plus one day); an expired
  claim is released or renewed by the person, not by the agent.

## 4. Isolation

| Shared thing | Rule |
| --- | --- |
| Working copy | One per agent (a separate checkout or worktree) |
| Branch | One per slice, merged to the trunk within the slice |
| Local services, ports, databases | One set per agent, or a booked slot |
| Shared environments | Booked like a team (shared pieces adaptation, section 8) |
| Temporary files | In the agent's own directory, never a shared one |

## 5. Roles between agents

| Role | Does | Never |
| --- | --- | --- |
| **Builder** | Implements one claimed slice | Verifies its own slice |
| **Verifier** | Runs the verification gates from specs, profiles and catalogs | Fixes what it finds; it reports |
| **Coordinator** (optional) | Splits work, claims slices, collects results | Accepts a result on a report; it checks the gates and the diff |

Add an agent only for an independent part that can run at the same time,
or for a review that must not start from the builder's reasoning. Never add
agents for roles the slice did not ask for.

## 6. Budgets

Every run has, before it starts:

- a **cost or token budget** and a **time limit**;
- a **retry limit** per failing step (default: 2), after which it stops and
  reports;
- a **model** chosen as the cheapest that can do the work; a stronger one
  only on evidence that the cheaper one failed.

Spend per slice is recorded; a slice that spends more than twice the median
is reviewed like rework.

## 7. Permissions

| Action | Agent alone | With a person's OK |
| --- | --- | --- |
| Read code, run tests, write in its branch | Yes | |
| Merge to the trunk after gates and human review | | Yes |
| Deploy to a shared environment | | Yes |
| Deploy or release to production, turn a flag on | | Yes, by the release lane owner or outcome owner |
| Migrate or delete data, revoke credentials | | Yes, named in the slice |
| Send anything outside (a message, a ticket, a publication) | | Yes, with its exact destination |
| Read production data or secrets | No; secrets are injected, never shown | |

An approval covers the action it names, once.

## 8. Handoffs

A builder that stops (limit, failure, end of session) leaves the slice in a
recorded state: what is done, what is not, the branch, the failing check.
The next agent or person starts from that record and the repository, not
from memory.

## 9. Metrics

| Metric | Shows |
| --- | --- |
| Collisions per sprint (overlapping changes, broken shared runs) | Whether claims and isolation work |
| Spend per slice, median and outliers | Cost and loops |
| Results accepted then reopened | Reports accepted without facts |
| Actions blocked waiting for a person, and their wait | Whether permissions are too tight |

## 10. Edge cases

| Situation | Response |
| --- | --- |
| Two agents need the same file for different slices | Recut so one slice owns the change, or run them in sequence |
| An agent hits its budget halfway | It stops, records the state; the person decides to raise the budget or recut |
| The verifier and builder disagree | The person decides with the evidence of both; the verdict feeds the catalog |
| An agent finds a secret in the code | It reports it for rotation; it never copies or uses it |
