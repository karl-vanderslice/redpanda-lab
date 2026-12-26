---
id: DRAFT-5
title: Keep a lab up read-only when its log holds a record it cannot replay
status: Draft
assignee: []
created_date: '2026-12-26T21:54:03Z'
labels:
  - sweep-2026-12b
  - implicit-states
  - needs-owner
dependencies: []
references:
  - labs/common/log.mjs:39
  - labs/common/log.mjs:44
  - labs/pos/server.mjs:40
  - labs/clearing/model.mjs:92
  - labs/siem/model.mjs:118
  - labs/inventory/model.mjs:103
  - labs/activity/model.mjs:104
  - labs/run:113
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMPLICIT STATES AND UNWRITTEN RULES | Damage: medium | Risk of the fix: medium | Disproof pass: narrowed

Each strict lab assumes its own current code wrote every record in its topic. Refusing a record that does not fit is deliberate (`docs/labs/activity.md:80`), but the app then exits and restarts forever, and nothing names a way back that keeps the history.

How it gets there:

1. A lab has recorded history.
2. Another message reaches the topic through the loopback broker ports (`labs/common/compose.yml:19-24`) or `labs/run <lab> rpk` (`labs/run:126`).
3. At the next start the app reads from the beginning and the record fails validation (`labs/common/log.mjs:41-48`).
4. The consumer crash handler exits the process (`labs/common/log.mjs:34-39`) and the container restart policy repeats it (`labs/pos/compose.yml:23`).

Enforced today: app code detects the bad record. Nothing limits who can write to the topic.

Who notices and how it recovers: the user, because the page never comes up. The records remain in the broker volume, but recovery is manual. `down` is the one supplied way to clear it and deletes everything (`labs/run:112-113`).

Second reader: narrowed the claim. History is not lost automatically, only by choosing `down`. A mismatch caused by a code edit can be cured with a compatible build, while a malformed record may need manual repair. In a scratch run with a stand-in broker client, one foreign record made six of six labs exit on two starts in a row. No real broker was used.

Related but separate: the point-of-sale price mismatch is its own item, because it needs a different replay rule.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: turn a replay failure into a read-only state that reports the topic, offset and reason in `/health` and names an export command to run before `down`. Never skip a record silently.

Damage prevented: One stray message no longer makes a lab unavailable with no explanation of how to keep its history.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 With one foreign record in the log, the app stays up, refuses writes and reports the topic, offset and reason
- [ ] #2 The message names a way to export the history before `down`
- [ ] #3 Valid logs replay exactly as before
<!-- AC:END -->
