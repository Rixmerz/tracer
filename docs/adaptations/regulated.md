# Adaptation: regulated domains

Payments, health, finance, personal data at scale, public sector: a
regulator or an auditor will ask who changed what, why, who approved it,
and whether it was tested. TRACER already keeps most of that chain
(method, section 16); this adaptation says what to add so the chain is
evidence an auditor accepts.

## 1. Principles

1. **The audit trail is a by-product,** built from the tracks, the decision
   log and the gates, never written after the fact.
2. **Separation of duties.** The person who builds a change is not the one
   who approves it, and the one who approves it is not the one who
   releases it, when the rule requires it.
3. **Controls are requirements.** Each regulatory control is written as a
   requirement with scenarios, linked like any other.

## 2. Additions to the method

| Point | Addition |
| --- | --- |
| Phase 1 | A **control map**: each applicable control (law, standard, internal policy) mapped to the requirements and scenarios that satisfy it; controls with no scenario block Ready |
| Gates | A **compliance gate**: every control touched by the slice has passing scenarios and its evidence stored; run by someone outside the building cell |
| Rework threshold | Stricter (default: 10 %) |
| Human review | Two reviewers on any slice that touches a control; the approver is recorded by name |
| Release | The release record names builder, reviewers, approver and releaser, the commit, the gate results and the change ticket, if a change board exists |
| Data | Retention and deletion of personal data are scenarios tested end to end (method, section 10.4) |
| Incidents | The reporting duty (who must be told, by when) is part of the incident runbook (operations adaptation, section 6) |

## 3. The audit package

For any release, the team can produce in minutes: the requirements and
controls it changed, the scenarios and their last results, the reviews and
approvals with names and dates, the deployed commit, and the decision log
entries. If producing it takes more than a query, the chain has a gap.

## 4. Edge cases

| Situation | Response |
| --- | --- |
| A change board meets weekly | The release lane follows it; flags turn work on between boards only if the board allows it (shared pieces adaptation, section 15) |
| An emergency fix cannot wait for approval | The rule names who may approve in an emergency, and the approval is recorded after within one working day |
| A control is ambiguous | The outcome owner and compliance write its interpretation in the decision log; the scenario tests that interpretation |
