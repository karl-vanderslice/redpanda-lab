---
id: RPLAB-53
title: Move the repeated command queue of eight lab servers into one shared helper
status: To Do
assignee: []
created_date: '2026-12-25T19:01:41Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/bitcoin/server.mjs:71
  - labs/clearing/server.mjs:26
  - labs/event-log/server.mjs:54
  - labs/inventory/server.mjs:37
  - labs/iot/server.mjs:91
  - labs/logistics/server.mjs:35
  - labs/siem/server.mjs:23
  - labs/pos/server.mjs:78
priority: medium
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: medium | Risk: medium

Eight lab servers each carry their own copy of the code that appends a command, waits for it to come back, gives up after 30 seconds, blocks further writes when the outcome is unknown, and runs commands one at a time. All of it repeats `labs/activity/server.mjs:19-55`. This is the code that protects against double writes, so eight drifting copies are a real upkeep cost, and `AGENTS.md` asks for shared code in `labs/common`.

Confirmed findings by pattern: repeated code 8. A second reading confirmed every location.

Locations:
- `labs/bitcoin/server.mjs:71-103` (20 lines)
- `labs/clearing/server.mjs:26-48` (14 lines)
- `labs/event-log/server.mjs:54-79` (20 lines)
- `labs/inventory/server.mjs:37-66` (20 lines)
- `labs/iot/server.mjs:91-126` (22 lines)
- `labs/logistics/server.mjs:35-63` (20 lines)
- `labs/siem/server.mjs:23-57` (22 lines)
- `labs/pos/server.mjs:78-104` (14 lines)

**Win:** 152 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** medium. Ordering, replay, unknown-outcome and shutdown rules differ slightly per lab, and a mistake could lose or repeat a write. Moving one lab at a time and running its end-to-end script each time reduces the risk.

**Direction:** Put one command-owner helper in `labs/common` and pass the per-lab differences in.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 152 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The eight servers and the activity server use one shared command helper
- [ ] #2 Every affected lab's end-to-end script passes, including duplicate and restart checks
- [ ] #3 A timed-out append still blocks further writes until restart in every lab
<!-- AC:END -->
