# The Token-Efficiency Playbook

In a multi-agent system, the bill is mostly not for doing work — it is for agents talking to each other. One department writes a 2,000-word report, the GM relays it, the owner reads it, another department reads it again: the same information is generated and consumed four times. Every technique below serves one principle: **generate information once, store it once, read it incrementally on demand.**

---

## 1. Never forward whole reports through chat

- **Why it saves**: forwarding means regenerating plus re-reading. The longer the report and the longer the chain, the more the waste multiplies. This is the single largest waste in multi-agent systems.
- **How**: the original goes into a file or the state table; chat carries only "link + one-line conclusion". Whoever needs detail reads the original — and only the part they need.

## 2. References are link + conclusion

- **Why it saves**: a one-line conclusion covers 80% of decision scenarios. Background material is opened on demand instead of pre-paying the full context.
- **How**: reports, dispatches, and approval items all use the same shape — conclusion first, evidence link after. Never paste the full background "for completeness".

## 3. One report replaces polling

- **Why it saves**: morning plan + midday progress + evening summary describes the same matter three times and spawns a trail of "noted" exchanges.
- **How**: one locked report per day (Collaboration Rule 4). The locked report is a snapshot; deltas are written as new rows, old content is never restated.

## 4. No change, no report; empty queue, no interruption

- **Why it saves**: a scheduled sweep that generates an "all normal" report every time is paying for zero information — and training the owner to ignore reports.
- **How**: sweeps diff the state first. No new approvals, no new blockers, nothing overdue: exit silently, produce no message at all.

## 5. Carry state in structured form

- **Why it saves**: long natural-language text must be read in full and re-understood every time; structured tables and JSON can be read by changed row and field only.
- **How**: fixed state-table fields (item / owner / status / blocker / deadline / approval). Agents filter by owner or status and load only their own rows.

## 6. Departments read only their own line's delta

- **Why it saves**: if every agent carries the whole company history, context grows linearly with the company's age, and most tokens go to re-reading old matters.
- **How**: a department's standing context is its role card + the current state of its own line + necessary cross-line conclusions (compressed by the GM into one line). History is archived to files and retrieved when needed, never resident.

## 7. Approvals as structured options

- **Why it saves**: free-text approvals must be parsed for intent, can be misread, and misreads cost rework conversations. Tapping an option is zero-ambiguity input.
- **How**: every decision item offers 2–4 explicit options plus a one-line recommendation. The owner taps; the item is queued. Notes are one sentence, only when necessary.

## 8. Standing rules short, details on demand

- **Why it saves**: the system prompt is a fixed cost paid in every conversation, every turn. Stuffing the whole operations manual into it taxes every single message.
- **How**: the resident layer holds only inviolable hard rules and the role definition — short, stable, rarely changed. Process detail, templates, and cases live in files and are read when a task triggers them.

## 9. Conclusions carry evidence pointers, not evidence dumps

- **Why it saves**: pasting full evidence is about looking credible, but readers rarely read it. A pointer is verifiable at zero cost.
- **How**: attach the source link or file path plus the key number after the conclusion. Expand only when challenged — challenges are far rarer than the cost of pre-paying the full text.

## 10. Wider authorization, fewer approval round-trips

- **Why it saves**: every ask-and-approve cycle is a full conversation round. Autonomous execution inside guardrails (Collaboration Rule 6) deletes most of them.
- **How**: pre-authorize reversible, low-risk decisions in the role cards; keep only the three owner-only categories. Lines with low error rates earn wider authorization over time.

---

### In one line

> Chat is a notification channel, not a database. Reports are snapshots, not livestreams. Context is a tool you fetch on demand, not luggage you carry.
