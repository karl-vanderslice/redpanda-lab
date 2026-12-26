---
id: RPLAB-59
title: Share the page refresh and pause logic across six lab pages
status: To Do
assignee: []
created_date: '2026-12-25T19:02:01Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/clearing/public/app.js:95
  - labs/event-log/public/app.js:106
  - labs/inventory/public/app.js:83
  - labs/siem/public/app.js:94
  - labs/iot/public/app.js:116
  - labs/logistics/public/app.js:94
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: low | Risk: medium

Six lab pages each carry their own code to refresh state, ignore a stale answer and pause updates. Four repeat `labs/activity/public/app.js:145-164` and line 216. The other two, IoT and logistics, repeat the abort-based version in `labs/pos/public/app.js:1-4` and 197-225.

Confirmed findings by pattern: repeated code 6. A second reading confirmed every location.

Locations:
- `labs/clearing/public/app.js:95-108` (7 lines)
- `labs/event-log/public/app.js:106-125` (7 lines)
- `labs/inventory/public/app.js:83-99` (7 lines)
- `labs/siem/public/app.js:94-117` (7 lines)
- `labs/iot/public/app.js:116-145` (12 lines)
- `labs/logistics/public/app.js:94-110` (14 lines)

**Win:** 54 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** medium. Each page has its own disconnected text and its own recovery of pending commands, and those must stay. A shared browser module also has to be copied by the shared UI step in `labs/common/default.nix`. The scripts do not cover the pages in a browser, so check pause, disconnect and recovery by hand.

**Direction:** Factor the repeated guard into one shared browser helper.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 54 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The six pages use one shared refresh helper
- [ ] #2 Pausing, losing the connection and reconnecting behave as before on each page
- [ ] #3 The shared module is served by all six lab images
<!-- AC:END -->
