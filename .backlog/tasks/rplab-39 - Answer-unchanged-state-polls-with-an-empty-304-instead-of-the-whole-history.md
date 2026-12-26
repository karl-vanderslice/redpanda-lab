---
id: RPLAB-39
title: Answer unchanged state polls with an empty 304 instead of the whole history
status: To Do
assignee: []
created_date: '2026-12-25T19:00:55Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/common/http.mjs:45
  - labs/activity/server.mjs:63
  - labs/activity/public/app.js:218
  - labs/event-log/server.mjs:107
  - labs/clearing/server.mjs:70
  - labs/siem/server.mjs:74
  - labs/trading/public/app.js:178
priority: high
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: high | Risk: low

Activity, event log, clearing and SIEM pages refetch the complete /api/state every 2 to 3 seconds, and trading and inventory poll the same way. The server rebuilds and serializes all history each time even when nothing changed, which blocks its single thread.

Evidence:
- activity, 5,301 records: 5.879 MB, median 65-116 ms per poll, every 2 s = 10.6 GB/hour per idle tab (calculated)
- event-log, 5,000 records: 5.314 MB, 47 ms; clearing, 5,001 records: 4.577 MB, 68 ms
- health check during 10 simultaneous polls: activity 62 ms, event-log 82 ms, SIEM 592 ms (node poll.mjs <lab> <seed>)
- labs/common/http.mjs:45 sends no-store and no ETag
- clearing prototype on the real server: first request 200, repeat 304 with 0 bytes, 200 again after a transfer; its unmodified e2e script passes (file-backed stand-in for the broker)

**Win:** Idle poll: 5.9 MB / 65 ms -> 0 bytes / 0.57 ms (measured, 114x); health during 10 polls 62 -> 10 ms.

**Risk:** low. The tag must also cover ready, fault and uncertain-write flags, or a page could show a stale write status.

**Direction:** Give /api/state an ETag built from a boot ID and a counter bumped on every visible state change, return 304 on a match, and use no-cache in place of no-store.

This removes the cost of idle polls. The separate items that shrink the activity and chat payloads cover the polls where something did change.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: Idle poll: 5.9 MB / 65 ms -> 0 bytes / 0.57 ms (measured, 114x); health during 10 polls 62 -> 10 ms

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A second poll with no new record returns 304 with an empty body in each polling lab
- [ ] #2 A new record, a fault or a readiness change produces a new tag
<!-- AC:END -->
