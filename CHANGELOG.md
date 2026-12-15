# Changelog

## 1.2.0 (2026-12-15)

- Anti-pattern catalog: new family 15, "Information is not interaction".
  What informs is read, not operated; overloading a component with
  information adds visual noise, and making it interactive as well adds
  friction on top. Five entries with how to detect them, and its row in the
  handbook (section 11).
- Component floors: a floor for informative components, not interactive by
  default. Keyboard operation and focus are now required only of interactive
  components, so informative ones add no keyboard stops.
- Visual rubric: two lines, one question per component and only operable
  things look operable.

## 1.1.0 (2026-12-09)

- Shared pieces adaptation: how several teams change, test and release the
  same pieces. One owner team and a contract per piece, piece change
  requests, trunk integration behind feature flags, one release lane per
  piece, contract tests across boundaries, booked environments and
  integration windows, a freeze point for mutating requirements, a validated
  inventory with an expiry, and UX, front end and back end working in
  parallel against the mock and the API contract.
- Six templates under `templates/shared/` and example 7, a shared piece.
- Portfolio adaptation: how many teams whose MEVs depend on each other plan
  and deliver. Dependency cards and a dependency map with critical paths,
  removing dependencies before managing them, chained forecasts, one
  portfolio order with a WIP limit, joint portfolio planning, a four-step
  escalation ladder, reserved capacity for platform teams, notification
  rules and portfolio metrics.
- Four templates under `templates/portfolio/` and example 8, a portfolio of
  teams.
- Operations adaptation: a run stream with reserved capacity next to the
  MEVs, run classes, operable releases (signals, objectives, recorded
  metric, runbook, rollback), incidents that preempt slices, fix slices and
  hotfixes through the trunk, technical debt paid by measured cost,
  retirement, security patches and upgrades. Four templates under
  `templates/operations/`.
- Evidence adaptation: the existing-code adaptation the handbook already
  cited but did not ship, without naming tools: three kinds of evidence, the
  orientation file, characterisation before change, specs from code and the
  MEV as a delta, unused code in three groups, the context budget.
- Agents adaptation: claimed slices, isolation, builder, verifier and
  coordinator, budgets, a permission table and handoffs. Template
  `templates/agents/agent-run.md`.
- Adoption adaptation: mapping to Scrum, Kanban and SAFe, a pilot MEV, and
  spreading team by team.
- Handbook: a release waits until the requirements it turns on are settled
  (stable before release), so production never iterates on a moving
  requirement.
- Handbook: security and privacy in the spec (section 10.4: permission
  failure paths, abuse scenarios, data classification, threat review) and in
  the Definition of Ready; partial releases in steps in phase 5; spec churn
  and reopening the contract when the MEV itself moves (section 15). Template
  `templates/threat-review.md` and example 9.
- AI features adaptation (evaluation set as spec, evaluation gate, model and
  prompt changes as releases, quality in production; template
  `templates/eval-set.md`), clients you cannot update (remote flags, support
  window, forced update, release train), regulated domains (control map,
  compliance gate, separation of duties, audit package) and agency (quoting
  in slices, capacity per client, priced scope changes, handover).
- Handbook: fixed dates and budgets in forecasting, with a cut order and a
  last decision point; the expectation contract carries them. Edge cases
  for experiments that become an MEV and for several markets.
- Operations: backups with tested restores, and people ready before a
  release (support, help, internal users, a note to users).
- Examples 10 (existing code with several agents) and 11 (a pilot).
- The handbook links every adaptation from section 20 (edge cases), section
  22 and section 23.

## 1.0.0 (2026-12-06)

- First tool-agnostic release of the method. TRACER is now the method alone:
  the handbook, the examples, the teams adaptation and the templates. No tool
  or plugin is named; each step is described by the kind of tool it needs.
