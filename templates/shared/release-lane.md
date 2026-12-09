# Release lane

```markdown
Piece: <name> · lane owner: <person>
Rhythm: <e.g. every Tuesday> · cut-off: <e.g. Monday 12:00, trunk green>
Hotfix path: trunk first, then deploy out of calendar; approved by <person>

Release <version> · <date> · commit <sha>
| Change | Team | Flag | State (dark / on / removed) | Outcome owner | Requirement settled (no pending change, confirmed on) |

Order with other pieces (providers first): <piece → piece>
Live check: <entrypoint checked, result>
Flags turned on since the last release: <flag, by whom, when>
Flags past their removal date: <flag → removal slice>
```
