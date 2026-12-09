# Changelog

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
- The handbook links both adaptations from section 20 (edge cases), section
  22 and section 23.

## 1.0.0 (2026-12-06)

- First tool-agnostic release of the method. TRACER is now the method alone:
  the handbook, the examples, the teams adaptation and the templates. No tool
  or plugin is named; each step is described by the kind of tool it needs.
