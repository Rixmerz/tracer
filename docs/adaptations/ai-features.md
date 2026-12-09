# Adaptation: AI features inside the product

TRACER is built for AI agents that write code. This adaptation is about
something else: products whose features call a model (classify, extract,
answer, generate). Their behaviour is not fully decided by the code: the
same input can give different outputs, and a new model, provider or prompt
changes behaviour without a line of code changing. The quality floor
(method, section 8.3) already asks for an accuracy threshold on real
samples; this adaptation says how that threshold is kept slice after slice
and in production.

## 1. Principles

1. **The evaluation set is the spec of an AI feature.** Its cases are
   scenarios; its threshold is the *correct* half.
2. **A model, provider or prompt change is a release.** It passes the same
   evaluation as a code change, and it can be rolled back.
3. **Measure in production, not only before.** Quality drifts when the
   inputs change, even if nothing was deployed.
4. **Cost and latency are part of the floor.**

## 2. The evaluation set

- **Cases from real samples** of the audience, with the expected output or
  a rule to judge it, labelled by someone the outcome owner trusts.
- **Coverage:** the common cases, the known hard ones, the failure cases
  (empty, malformed, hostile, out of scope) and every case that escaped to
  production.
- **Size:** enough that the threshold means something (default: at least
  100 cases per capability, more when the decision is costly).
- **Kept apart:** cases used to tune prompts are not the ones that judge the
  result.
- **Personal data** in the cases follows the data classification (method,
  section 10.4): anonymised, or stored where that class may live.

## 3. Gates for AI slices

| Check | When | Passes when |
| --- | --- | --- |
| Evaluation | Every slice that touches the feature, and every model, provider or prompt change | The score meets the threshold of the quality floor, and no case that passed before now fails without a reason recorded |
| Deterministic parts | Every slice | Parsing, validation, routing and fallbacks are tested with fixed model answers (recorded or stubbed), like any code |
| Abuse | Every slice that changes an input | Prompt injection, data leaking between users and out-of-scope requests are cases in the set |
| Cost and latency | Every evaluation run | Cost per use and latency at the 95th percentile within the floor |

A judgement by another model counts as evidence only after it was checked
against human labels on a sample, and its agreement is recorded.

## 4. Designing for being wrong

Every AI capability's critical flow has a failure path for a wrong answer:
the person can see that it came from a model, correct it, and the
correction is recorded as a new case. A decision that cannot be undone
(money, a message sent, a record deleted) needs a person's confirmation or
a confidence threshold below which a person decides.

## 5. Changing the model, provider or prompt

- The model and prompt version are pinned and recorded with each release.
- A change runs the full evaluation, then goes out behind a flag or to a
  group first (method, phase 5, partial releases).
- A provider deprecating a model is a run card with its date (operations
  adaptation, section 4).

## 6. In production

- Record inputs, outputs, model version, cost and latency per call, within
  the data classification.
- Sample outputs every week for human review; the misses become cases.
- Signals (operations adaptation, section 5) include the quality measured
  on the sample, the rate of corrections by people, cost per use and
  latency.

## 7. Edge cases

| Situation | Response |
| --- | --- |
| No real samples exist yet | Collect them before the slice: the mock and the audience tests can gather them. Synthetic cases may start the set but never close it |
| The score varies between runs | Run each case several times and use the rate; set the threshold on the rate |
| The threshold is not reached | No release (method, section 20); improve the approach in more slices or revisit the contract |
| The provider changes the model under the same name | Pin a dated version when the provider offers it; otherwise the weekly sample is the signal |

## 8. Template

- [Evaluation set](../../templates/eval-set.md)
