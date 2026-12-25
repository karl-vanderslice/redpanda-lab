---
id: DRAFT-10
title: Push a short task list, not every transcript, to agent-messaging clients
status: Draft
assignee: []
created_date: '2026-12-25T19:01:23Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/agent-messaging/server.mjs:20
  - labs/agent-messaging/state.mjs:58
priority: medium
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: medium | Risk: low

Each log event sends every connected browser a frame with every task and all model output so far, though the page shows one transcript at a time. The cost per event grows with total history. The first version of this finding pushed single tasks and needed catch-up logic; this one keeps full-list frames, so any frame alone brings a client up to date.

Evidence:
- 1,000 tasks with 1,000-character answers, real server and live stream: 4,388,237 bytes and 33.3 ms CPU per event -> 221,088 bytes and 11.7 ms (node am.mjs 1000)
- 100 tasks: 437,236 -> 22,187 bytes per event; CPU unchanged at 8.3 ms
- headless Chromium, 200 tasks: the original and prototype pages show the same text for 4 selected tasks
- labs/agent-messaging/server.mjs:20 announce()

**Win:** 4,388,237 -> 221,088 bytes per event at 1,000 tasks (19.8x) and 33.3 -> 11.7 ms CPU (measured prototype).

**Risk:** low. No partial updates, so stalled and reconnecting clients behave as today. /api/tasks is unchanged. The frame still grows with task count, a tab open across the upgrade needs a reload, and this lab's e2e script was not run because it needs the model.

**Direction:** Send every task's id, short title, status and step states in the live frame. Fetch the selected transcript from the existing /api/tasks/<id> route when its version changes.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: 4,388,237 -> 221,088 bytes per event at 1,000 tasks (19.8x) and 33.3 -> 11.7 ms CPU (measured prototype)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An event with 1,000 tasks loaded sends under 250 KB to a connected client
- [ ] #2 A selected running task shows new model output without a reload
- [ ] #3 A client that reconnects shows the same task list as a fresh load
<!-- AC:END -->
