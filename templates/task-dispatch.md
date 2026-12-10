# Task Dispatch Template

> Confirmed-delivery dispatch: after creating the row in the state table, the full text of this dispatch must be delivered to the responsible department, and an acceptance receipt carrying an execution anchor must come back. No receipt = not dispatched.

```markdown
## Dispatch #{{id}}: {{task title}}

- Responsible department: {{department}}
- Deadline: {{date and time, with timezone}}
- Background (one line): {{why this matters, with a link to the background file}}
- What to do:
  1. {{action one, with the deliverable's exact form}}
  2. {{action two}}
- Acceptance criteria: {{a measurable definition of done, e.g. file in the specified folder + link written back to the state table + mobile screenshot}}
- Red lines for this dispatch: {{explicitly forbidden, e.g. do not change live settings / do not send anything externally / do not touch other departments' files}}
- Hold conditions: {{if a prerequisite is unresolved, state what release it waits for; otherwise "none"}}

### Acceptance receipt (filled in by the responsible department)

- Accepted. Execution anchor: {{scheduled job / calendar slot / start time / file path — proof it is actually scheduled}}
- Expected delivery: {{time}}
- Questions or blockers: {{none / describe}}
```
