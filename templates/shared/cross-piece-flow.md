# Cross-piece flow

Extends the [critical flow](../critical-flow.md) for a flow that crosses
pieces owned by several teams.

```markdown
Flow: <id and name> · flow owner (team): <team>
Critical flow: <link>

Path
| Step | Piece | Owner team | Boundary crossed | Contract version |

Tests
| Level | Where it runs | Status |
| Consumer contract tests | <each consumer pipeline> | |
| Provider contract tests | <each provider pipeline> | |
| Flow with stubs | <flow owner pipeline> | |
| Joint flow test | integration window <date> | |

Success path: <steps and correct criteria>
Failure paths: <per piece: what the person sees when it fails>
A red joint test with green stubs means: the contract at <boundary> is wrong; fix the contract first.
```
