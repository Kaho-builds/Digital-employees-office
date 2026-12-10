![Digital Employees + Office](assets/banner.svg)

**English** | [简体中文](README.zh-CN.md)

# Digital Employees + Office · An Operating System for a One-Person AI Company

> One human founder, a team of AI employees — how a company actually gets run this way.

This is not a concept demo. It is the open-source blueprint of a system that runs a real business every day: one founder operating a cross-border e-commerce store, with SEO, social media, brand, content, engineering, customer service, and legal all staffed by AI department agents. The founder does only three things — set direction, approve decisions, and handle actions that require their own accounts.

The system has three layers:

1. **The Office (visual layer)** — a three-floor office with 11 workstations. The General Manager sits on the management floor; a status board shows in real time who is working, what is waiting for the owner's call, and what is blocked. Approvals are one tap on the approval panel and land straight in the execution queue.
2. **Digital Employees (organization layer)** — a General Manager Agent plus one agent per department, each with a role card: what it owns, what inputs it consumes, what outputs it owes, and what must be escalated.
3. **The Collaboration Protocol (rules layer)** — six hard rules that prevent the classic multi-agent failures: distorted hand-offs, duplicated reporting, tasks nobody actually picked up, approvals executed twice, and context blow-ups that burn tokens.

## Architecture at a glance

![Organization and data flow](assets/architecture.svg)

```mermaid
flowchart TD
    BOSS["👑 Owner (human founder)<br/>direction · approvals · own-account actions"]
    GM["🧭 General Manager Agent<br/>single hub: dispatch · verify · summarize"]
    subgraph DEPT["Department agents"]
        SEO["SEO"]
        SOC["Social"]
        BRAND["Brand"]
        CONTENT["Content"]
        ENG["Engineering"]
        CS["Service"]
        LEGAL["Legal"]
    end
    TABLE[("📋 State table + files<br/>single source of truth")]
    QUEUE[("✅ Approval queue<br/>tap to approve → execute → write back")]
    OFFICE["🏢 The Office<br/>status board · workstations · approval panel"]

    BOSS -->|"one locked report a day / approvals"| GM
    GM -->|"task dispatch (confirmed delivery)"| DEPT
    DEPT -->|"progress / deliverables / blockers"| TABLE
    GM -->|"reads state, summarizes"| TABLE
    BOSS -->|"tap to approve"| QUEUE
    QUEUE -->|"execute and write back"| GM
    TABLE --> OFFICE
    QUEUE --> OFFICE
    OFFICE --> BOSS
```

![The three-floor office](assets/office-layout.svg)

## The core idea: coordination without burning tokens

The expensive part of a multi-agent system is not the model — it is **wasted context**: departments forwarding whole reports to each other, the owner drowning in polling-style status updates, every agent carrying the entire company history. This protocol is designed the other way around:

- **State lives in tables and files, not chat** — one source of truth; chat carries only links + conclusions.
- **The one-report-a-day rule** — a single locked daily report replaces all-day polling. No change, no report.
- **Confirmed-delivery dispatch** — writing a task in the table is not dispatching it. The receiving department must reply with an acceptance receipt carrying an execution anchor, so "I thought someone had it" cannot happen.
- **The approval queue** — the owner taps an option and the item is queued; results are written back to the same item; approved items are greyed out so nothing runs twice.
- **Tiered authorization** — inside pre-approved guardrails, employees run autonomously and report results only. Just three kinds of decisions come back to the owner: actions on the owner's own accounts, directional trade-offs, and external commitments or new spending.
- **Incremental context** — each department reads only the delta of its own line, never the whole company history.

![One day, one report](assets/workflow.svg)

Details: [`docs/collaboration.md`](docs/collaboration.md) and [`docs/token-efficiency.md`](docs/token-efficiency.md).

## Repository structure

```
digital-employees-office/
├── README.md                  # this file (English)
├── README.zh-CN.md            # 简体中文版
├── LICENSE                    # MIT
├── assets/                    # banner & diagrams (SVG)
│   ├── banner.svg
│   ├── architecture.svg
│   ├── office-layout.svg
│   └── workflow.svg
├── office/
│   └── index.html             # single-file demo: status board + workstations + approval panel
├── agents/                    # digital employee roster
│   ├── README.md              # roster overview
│   ├── general-manager.md     # General Manager role card
│   ├── seo.md
│   ├── social-media.md
│   ├── brand-design.md
│   ├── content.md
│   ├── engineering.md
│   ├── customer-service.md
│   └── legal.md
├── docs/
│   ├── architecture.md        # organization & data flow
│   ├── collaboration.md       # the six collaboration rules
│   └── token-efficiency.md    # the token-efficiency playbook
├── templates/
│   ├── task-dispatch.md       # task dispatch format
│   ├── daily-report.md        # locked daily report format
│   └── approval-queue.example.json
└── data/
    └── demo-state.json        # fictional demo state
```

## Quick start

**See the demo**: open `office/index.html` in a browser. No build step, no network needed. It shows the status board, the workstation floors, and a working "Waiting for your call" approval panel — all fictional demo data.

**Build your own**:

1. Read `docs/collaboration.md` first and lock in the six rules — that is the foundation; the interface is just a shell.
2. Turn each role card in `agents/` into a system prompt for your agents (skeletons included; replace the `{{ }}` placeholders with your business).
3. Set up one state table (a spreadsheet or a JSON file both work), using `data/demo-state.json` as the field reference.
4. Dispatch with `templates/task-dispatch.md`, report with `templates/daily-report.md`, and run approvals through the structure in `templates/approval-queue.example.json`.
5. Point `office/index.html` at your own state table instead of the embedded demo data, and it becomes your office.

## Notes

- Every company, product, and number in this repository is **fictional demo data**. It contains no real business information.
- The protocol and templates are model- and platform-agnostic; they work with any toolchain that supports multiple agents or conversations.
- License: MIT, see [`LICENSE`](LICENSE). Author: Kaho.
