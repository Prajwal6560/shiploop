# ShipLoop

A lightweight feedback-to-roadmap board for small teams and student projects.

**Live demo:** https://prajwal6560.github.io/shiploop/

## Problem
Small teams collect feature requests in chats and notes, then build whatever was mentioned last.
This is a hypothesis. It has not yet been validated with user interviews.

## Solution
- Capture feedback as a problem, not a feature
- Rank with RICE: reach × impact × confidence ÷ effort
- Move items across Inbox, Planned, Building, Shipped
- Count key actions to see where usage stops
- Export to CSV

## Decisions and trade-offs
| Decision | Why | Cost |
|---|---|---|
| No backend in v1 | Fast to ship and test the idea | Data stays in one browser |
| RICE shown beside votes | Votes alone favour loud users | Estimates are subjective |
| No framework or build step | Deploys anywhere | Harder to scale the code |

## Success metrics to test
- A new user adds an item within 2 minutes
- A user edits at least one RICE score
- A user returns within a week

The in-app insights are local event counts, not real analytics or a per-user funnel.

## Next (v2)
1. Interview 5 users and record what changes
2. Python (FastAPI) API with a database for shared boards
3. Sign-in, one vote per user, server-side analytics

## Run
Open `index.html`.
