---
id: RPLAB-40
title: Send post cards, not all receipts and read history, to the activity page
status: To Do
assignee: []
created_date: '2026-12-25T19:00:57Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/activity/model.mjs:137
  - labs/activity/model.mjs:143
  - labs/activity/server.mjs:63
priority: high
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: high | Risk: low

The activity page needs titles, counts and likes, but /api/state sends every article body, every read event and every command receipt. The page uses the receipts only for their count. The feed and article routes also build a snapshot of everything before picking what they need.

Evidence:
- 100 profiles, 200 posts, 5,000 reads: /api/state 5.879 MB, median 65-116 ms; feed 952 KB, 10-22 ms
- at 200 KB/s one refresh takes 35.5 s (node slow.mjs activity activity 65000)
- labs/activity/model.mjs:137 snapshot; labs/activity/public/app.js reads only operations.length

**Win:** 5.879 MB -> 0.061 MB and 65 -> 2.9 ms per changed refresh; 35.5 s -> 0.3 s at 200 KB/s (measured prototype).

**Risk:** low. The e2e script reads reads, readers and operations from /api/state and would need the per-command and article routes.

**Direction:** Return a summary from /api/state and /api/feed (no body, reads or receipts, plus an operation count) and look up articles directly by ID.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: 5.879 MB -> 0.061 MB and 65 -> 2.9 ms per changed refresh; 35.5 s -> 0.3 s at 200 KB/s (measured prototype)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 /api/state is under 100 KB with 200 posts and 5,000 reads
- [ ] #2 The page still shows read counts, distinct readers, likes and receipt count
<!-- AC:END -->
