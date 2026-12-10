# The Collaboration Protocol: Six Hard Rules

Multi-agent systems rarely fail on model capability. They fail on organization: distorted hand-offs, tasks nobody picked up, reporting spam, approvals executed twice. The six rules below come from a real one-person AI company in daily operation, and each one maps to a real failure mode. Bake them into every agent's standing rules and the system runs steady.

![One day, one report](../assets/workflow.svg)

---

## Rule 1: Single chain of command

**The owner talks only to the General Manager. Departments never message sideways.**

- Every instruction, approval, and follow-up from the owner goes to the GM agent.
- Departments do not assign work to each other or relay the owner's words. Cross-team work is split, re-dispatched, and verified by the GM.
- A department that receives work outside its roster stops and reports to the GM. It does not quietly accept it or pass it along.

Why: every sideways relay distorts the message once more, and nobody owns the outcome. A single hub gives every matter exactly one accountable owner, and the human only has to maintain one thread of context.

## Rule 2: State lives in tables and files, not chat

**One source of truth: the state table plus deliverable files. Chat carries links + conclusions only.**

- Progress, deliverables, and blockers are written by each department into the state table or deliverable files.
- Forwarding whole reports between conversations is forbidden; references are a file/table-row link plus a one-line conclusion.
- "What's the status?" is always answered by reading the table, never by scrolling chat history.

Why: chat history is quicksand — unsearchable, unauditable, and every agent pays context to re-read it. Tables and files are structured and read incrementally by row, an order of magnitude cheaper.

## Rule 3: Confirmed-delivery dispatch

**A row in the table is not a dispatched task. Dispatch means delivery plus an acceptance receipt.**

- After creating the row in the state table, the GM must deliver the full task text into the responsible department's conversation or workspace.
- The department replies with an acceptance receipt that carries an **execution anchor**: a real trigger — a scheduled job, a calendar slot, a file path, a concrete start time — proving the work is actually scheduled, not just verbally agreed.
- A dispatch without a receipt counts as not dispatched, and the GM chases it. The fault is recorded against the dispatcher, not the department.
- Verification covers the execution anchor too, not just the deliverable.

Why: the most common accident is "it was in the table, but the owner of the task never saw it" — discovered at the deadline, with nobody having done the work. Confirmed delivery plugs that hole at dispatch time.

## Rule 4: The one-report-a-day rule

**There is exactly one report per day.**

- At a fixed time (for example 21:30), the GM locks the day's summary into the state table: decisions for the owner on top, then four quadrants — Urgent & important / Blockers / Awaiting approval / Awaiting direction (format: `templates/daily-report.md`).
- Blockers are itemized: what is blocked, waiting on whom, blocked for how long. Anything blocked over a day is listed explicitly; the owner should never have to ask.
- The owner approves inline in the table; the GM reports back the next day, line by line. Questions get direct answers with evidence, never a bare "noted".
- All morning-plan / midday-progress / evening-progress polling reports are abolished. Unchanged matters are not re-reported.

Why: polling reports burn money three times — employees generate them, the GM relays them, the owner reads them — and they manufacture an illusion of busyness. One locked snapshot has the highest information density.

## Rule 5: The approval queue

**Approvals are structured, queued, executed, and written back. Approved items stay visible, greyed out.**

- Decisions are written as structured items (question / options / background link / recommendation), never as long chat messages.
- Tapping an option completes the approval; it is mirrored into one shared execution queue.
- The executor claims the item, does the work, and writes the result back to the same item. The full trail is auditable: who proposed it, what was approved, who executed it, with what result.
- Approved items stay greyed out and cannot be claimed again; morning syncs must never flip an approved item back to pending.

Why: free-text approvals get missed, misread, and executed twice. A queue turns "what the owner meant" into machine-executable, auditable state.

## Rule 6: Tiered authorization

**Inside the guardrails, run autonomously and report results. Only three kinds of decisions return to the owner.**

Within standing rules and budget guardrails, employees handle daily execution, cross-team coordination (via the GM), and inspect-fix loops **without asking first — they report results only**. Only these three come back to the owner for a final call:

1. **Actions on the owner's own accounts** — logins, payments, review submissions, identity verification. Always the owner personally.
2. **Directional trade-offs** — changing locked positions, business direction, or the substance of external commitments.
3. **External commitments and new spending** — contracts, quotes, new paid subscriptions and purchases.

Authorization scales with error rate: lines that run clean earn more autonomy; lines that keep producing incidents have it revoked and go back to pre-approval. Trust is earned, not configured.

Why: asking about everything makes the owner the bottleneck of the whole company; authorizing everything leaves incidents unowned. Tiered authorization reserves the owner's attention for irreversible decisions.

---

## Supporting discipline (short version)

- **Evidence first**: every conclusion cites its source; without evidence it is labeled "to be verified". Never use something you wrote yourself as proof of "matches the official source".
- **The archived file is the version**: approved text is whatever the archived file says. Compare word for word before sending; never finalize from a retelling.
- **Holds outrank schedules**: while an unresolved hold is in place, execution waits for the release message — even if the calendar says today.
- **Verify in the real environment**: presentation checks run against the real entry point, not a cache-busting side path that only proves itself.
