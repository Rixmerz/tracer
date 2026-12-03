# Architecture decision record

One architecture decision per record, written once, for the destination. Keep
it wherever the project's spec tool keeps its ADRs.

**Limits and quotas** is required for any design that uses a metered service
(a key-value store, a queue, email, a third-party API, database
connections). It is checked at the Quality floor gate.

```markdown
## ADR <n> · <decision in one sentence>
Context: <the requirement or constraint that forces a decision>
Decision:
Alternatives dropped: <each with its reason>
Consequences:

### Limits and quotas
<"None: no metered service is used", or one row per metered resource and
limit>

| Metered resource | Plan and its limit per period | Computed usage per period, with the formula | Margin (limit - usage, and % of the limit used) |
| ---------------- | ----------------------------- | ------------------------------------------- | ----------------------------------------------- |
| <e.g. key-value writes> | <plan: n per day> | <items x runs per day x writes each = n per day> | <n left, n % used> |

Over 50% of a limit: <for each such resource, what happens at the limit
(requests rejected, data lost, delay, extra cost), how the person learns of it
and what the design does then; "none over 50%" otherwise>
```

Count the worst normal period, not the average: every caller, every scheduled
run, retries included. A limit that is not known is looked up in the plan's own
documentation, never guessed. Usage over the limit means the design changes, or
the plan does.
