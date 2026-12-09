# Requirement with scenarios

```markdown
### Requirement: <capability in one sentence>
The system SHALL <behaviour>.

Capability: <entry in the capability map>
Audience: <profile>
Round: base / empathy
Expectation level: basic / performance / differentiator
Who may do it: <roles> · data stored: <field: public / internal / personal / secret>

#### Scenario: <name>
- WHEN <trigger>
- THEN <observable outcome>
- WORKS: <technical result>
- CORRECT: <what the audience must see and be able to do, checkable line by line>

#### Scenario: <abuse or no-permission case>
- WHEN <a person without permission, or a hostile input>
- THEN <what must not happen, and what that person sees>
```
