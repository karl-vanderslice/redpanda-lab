---
id: DRAFT-3
title: Record which sensor limits applied to each reading in the IoT log
status: Draft
assignee: []
created_date: '2026-12-26T21:54:00Z'
labels:
  - sweep-2026-12b
  - sources-of-truth
  - needs-owner
dependencies: []
references:
  - labs/iot/server.mjs:10
  - labs/iot/server.mjs:15
  - labs/iot/server.mjs:55
  - labs/iot/server.mjs:99
  - docs/labs/iot.md:72
  - labs/clearing/model.mjs:45
  - labs/iot/server.mjs:54
priority: medium
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
MULTIPLE SOURCES OF TRUTH | Damage: medium | Risk of the fix: low | Disproof pass: survives

An alert history should show what happened under the limits in force at the time. The IoT lab rebuilds alerts from today's limits at every start and does not record which limits applied. The limits have only ever had one value in the current code, so this disagreement is theoretical.

How it gets there:

1. A reading is accepted and stored with only the command, a schema number and a time (`labs/iot/server.mjs:99`).
2. Someone edits a temperature limit or the low battery limit (`labs/iot/server.mjs:10-15`).
3. The app restarts and replays the log. `labs/iot/server.mjs:54-57` decides every old alert again from the new constants.
4. Alerts that fired may vanish, and alerts that never fired may appear.

Enforced today: nowhere. `docs/labs/iot.md:72` says the limits belong to the code and gives no warning about history. The clearing lab does have the safeguard: it stores its policy and rejects a different one (`labs/clearing/model.mjs:44-48`).

Who notices and how it recovers: nobody. The app starts normally. Restoring the old constants restores the old history, if someone remembers them.

Second reader: looked for a stored version, a validator or a repair branch and found none on the replay path. The changed-limit replay was traced by reading and was not run.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: write a versioned limits record to the log, as the clearing lab does, and judge each reading by the version in force when it was accepted. Treat existing logs as version 1 with today's limits.

Damage prevented: Past alerts keep the meaning they had when they fired, instead of being silently rewritten.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Raising the low battery limit and restarting leaves earlier alert history unchanged
- [ ] #2 New readings use the new limit
- [ ] #3 An unknown limits version fails with a clear message
<!-- AC:END -->
