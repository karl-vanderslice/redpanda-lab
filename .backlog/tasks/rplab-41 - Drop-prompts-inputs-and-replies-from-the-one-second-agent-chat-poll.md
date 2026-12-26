---
id: RPLAB-41
title: Drop prompts, inputs and replies from the one-second agent chat poll
status: To Do
assignee: []
created_date: '2026-12-25T19:01:01Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/agent-chat/server.mjs:177
  - labs/agent-chat/public/app.js:246
priority: high
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: high | Risk: low

The chat page polls /api/state every second and gets every job ever run, including the full model input (up to 6,000 characters), prompt and reply. The page uses that list only to count pending, running and failed jobs.

Evidence:
- 1,000 finished jobs with 500-character turns: 7.57 MB and 31.2 ms of server time per poll; 3,000 jobs: 22.7 MB and 154 ms (node chat.mjs, real state.mjs with a copy of the summary shape)
- labs/agent-chat/server.mjs summary() returns [...state.jobs.values()]
- labs/agent-chat/public/app.js:246-248 only filters by status

**Win:** 7.57 MB -> 0.10 MB and 31.2 -> 0.25 ms per poll at 1,000 jobs (measured).

**Risk:** low. The e2e script checks status and attempts through /api/state, so keep attempts or move that check to /api/jobs.

**Direction:** Return counts, or ID, status and due time per job, from /api/state; full jobs already have their own route.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: 7.57 MB -> 0.10 MB and 31.2 -> 0.25 ms per poll at 1,000 jobs (measured)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 /api/state with 1,000 finished jobs is under 200 KB
- [ ] #2 Pending, running and failed counts on the page are unchanged
<!-- AC:END -->
