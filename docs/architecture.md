# Architecture: Organization, the Three-Floor Office, and Data Flow

![Organization and data flow](../assets/architecture.svg)

## 1. Organization

```
Owner (human founder)
   │  talks only to the General Manager: direction, approvals, own-account actions
   ▼
General Manager (AI agent, the single hub)
   │  dispatch, verification, summaries, chasing blockers
   ├── SEO
   ├── Social Media
   ├── Brand Design
   ├── Content
   ├── Engineering
   ├── Customer Service
   └── Legal
```

Design points:

- **The owner has exactly one direct report**: the General Manager. The owner never directs departments, and departments never go to the owner. Everything converges through the GM, so the owner's attention is spent only on decisions.
- **No sideways messaging between departments**: cross-team work is split and re-dispatched by the GM. Sideways relay is the number-one source of distortion and duplicated work in multi-agent systems.
- **Each department is an isolated context**: its own role card (see `agents/`), its own row in the state table, its own file area. It reads only the delta of its own line and never carries the whole company history.
- **The roster scales**: the example roster has 11 workstations (including the GM and spare seats). Adding a department means three synchronized changes: a new role card, a new row in the state table, and a new workstation in the office.

## 2. The three-floor office

The office is the visual layer of the system, laid out as a three-floor building (a 3D scene or a flat status board both work — what matters is the information layering):

![The three-floor office](../assets/office-layout.svg)

| Floor | What lives there | Why |
|---|---|---|
| Floor 1 · Lobby & execution | Department workstations, status bubbles (working / waiting / blocked) | See at a glance who is busy, who is idle, who is stuck |
| Floor 2 · Management | GM's office, meeting room, data wall | Where summaries and decisions happen; the numbers must stay readable, with nobody standing in front of the screen |
| Floor 3 · Owner's office | The "Waiting for your call" approval panel, the locked daily report | The owner's floor holds only what needs the owner personally |

The status board always shows three counters: **Working / Waiting for your call / Blocked**. Those three numbers are everything the owner needs on first glance.

`office/index.html` in this repo is a single-file demo implementation of this layout (status board + workstation floors + approval panel). Open it directly, or use it as the front-end skeleton for your real data.

## 3. Data flow

### 3.1 One source of truth for state

Every department writes its progress, deliverables, and blockers into **one state table** (spreadsheet, JSON, or database) and **deliverable files**. Chat never carries state; it carries only links plus a one-line conclusion.

```
Departments work ──write──▶ State table / files ◀──read── GM summarizes
                                  │
                                  └──▶ Office status board (read-only render)
```

The payoff: anyone — the owner, or a newly added agent — reads the same place to learn the current state. There is no "he said it's done, she said she never got it" version war, and context is read by row, on demand, instead of being hauled around in bulk.

### 3.2 The approval queue

Anything that needs the owner's call does not go into a long chat message. It goes into the **approval queue**:

1. The GM (or a department, via the GM) writes the decision as a structured item: question, options, background link, recommendation.
2. The owner taps an option on the approval panel (or in the state table's approval column), optionally with a one-line note.
3. The approval is mirrored into **one shared execution queue**; the item flips to "approved" and stays visible, greyed out, for audit.
4. The executor claims it, does the work, and writes the result back to the same item, which flips to "executed".
5. Approved items can never be claimed twice — this prevents both "the same thing executed twice" and "an approved item flipping back to pending".

Item structure: see `templates/approval-queue.example.json`.

### 3.3 The locked daily report

At a fixed time each day (for example 21:30), the GM **locks** the day's summary into the state table: decisions waiting for the owner on top, then four quadrants — Urgent & important / Blockers / Awaiting approval / Awaiting direction. The owner approves inline in the table. The next day, the GM reports back line by line on how each approval was handled — questions must be answered directly with evidence, never with a bare "noted".

A locked report is a snapshot: later state changes are written as new rows, never edited into the old snapshot. History stays auditable.

### 3.4 Scheduled sweeps

A periodic sweep does exactly two things: read the approval queue (execute and write back anything newly approved) and read the state table (escalate overdue blockers). When the queue is empty and nothing has changed, the sweep exits **silently** — no message, no burned context.

## 4. One complete flow, end to end (demo)

1. Social Media writes a blocker into the state table: "New product photos haven't arrived; today's post schedule is at risk", status: blocked.
2. The GM reads the blocker and dispatches a task to Brand Design (using the dispatch format in `templates/task-dispatch.md`). Brand replies with an acceptance receipt and a delivery anchor (file path + time).
3. Brand delivers the image files and updates the state table to delivered; Social reads the state and resumes scheduling. Not one sideways chat message was exchanged.
4. In the evening's locked report, the blocker appears in the Blockers quadrant, marked resolved; meanwhile "next week's product direction" lands on the approval panel.
5. The owner taps an option; the item enters the queue. The next day the GM claims it, splits it into department tasks, and writes the execution result back to the item.
