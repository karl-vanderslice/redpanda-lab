---
id: DRAFT-21
title: Refuse an IoT reading whose sequence number jumps far beyond the last one
status: Draft
assignee: []
created_date: '2026-12-26T21:54:34Z'
labels:
  - sweep-2026-12b
  - implicit-states
  - needs-owner
dependencies: []
references:
  - labs/iot/server.mjs:32
  - labs/iot/server.mjs:49
  - labs/iot/server.mjs:53
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMPLICIT STATES AND UNWRITTEN RULES | Damage: low | Risk of the fix: low | Disproof pass: narrowed

A device's sequence number should rise in small steps. The lab accepts any higher number up to the largest safe integer and has no way back down.

How it gets there:

1. A reading with the largest safe integer as its sequence passes validation (`labs/iot/server.mjs:32`).
2. It is higher than the last one, so it is accepted (`labs/iot/server.mjs:49`) and becomes the device's last value (`labs/iot/server.mjs:53`).
3. Every later normal reading is refused as stale with 409, and the next higher number fails validation with 400.
4. An alert open at that point cannot close, because no new reading can reach the device.

Enforced today: nowhere. Validation asks only for a positive safe integer. `docs/labs/iot.md:41` says gaps are allowed, so the ordering rule itself is intended.

Who notices and how it recovers: the sender, through 409 replies, and anyone who sees the alert stay open. At the maximum there is no recovery in the retained history. Other devices are not affected.

Second reader: narrowed the claim. A restarted counter or an ordinary jump is not permanent: any higher number works, and the page proposes one automatically (`labs/iot/public/app.js:47-49`). Only the maximum safe integer leaves no valid successor. This was confirmed on a copy of the validator.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: before publishing, refuse a jump larger than a fixed gap such as 1,000,000. A boot number for restarted counters is needed only if real devices are ever used.

Damage prevented: One absurd counter value does not silence a sensor and freeze its open alert.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A sequence more than the allowed gap beyond the last one is refused and writes nothing
- [ ] #2 The next normal reading is accepted and can close an open alert
- [ ] #3 Ordinary small gaps are still accepted, and old logs still replay
<!-- AC:END -->
