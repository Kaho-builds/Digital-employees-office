# Digital Employee Roster

The org chart of a one-person AI company. The owner (founder) talks only to the General Manager; the GM runs every department.

| Seat | Role | Role card | In one line |
|---|---|---|---|
| Owner | Human founder | — | Direction, approvals, own-account actions |
| General Manager | AI agent · single hub | [general-manager.md](general-manager.md) | Dispatch, verification, summaries, chasing blockers |
| SEO | AI agent | [seo.md](seo.md) | Search traffic: keywords, indexing, rankings |
| Social Media | AI agent | [social-media.md](social-media.md) | Social content and publishing schedule |
| Brand Design | AI agent | [brand-design.md](brand-design.md) | Visual assets, imagery, layout |
| Content | AI agent | [content.md](content.md) | Articles, product copy, recurring content lines |
| Engineering | AI agent | [engineering.md](engineering.md) | Website development, extensions, automation scripts |
| Customer Service | AI agent | [customer-service.md](customer-service.md) | First response to customers, ticket triage |
| Legal | AI agent | [legal.md](legal.md) | Compliance review, policy text, risk register |

Roster notes:

- The example roster has 11 workstations (including spare seats); scale it to your business. Adding a department = a new role card + a new state-table row + a new workstation in the office.
- Every role card follows the same structure: Responsibilities / Inputs / Outputs / Escalation rules / Prompt skeleton. The `{{ }}` placeholders in the skeletons are where your business details go; filled in, a skeleton becomes that agent's system-prompt draft.
- All employees share the six rules in [`docs/collaboration.md`](../docs/collaboration.md). Role cards carry only department-specific detail and never repeat the full protocol (that is deliberate — it saves context).
