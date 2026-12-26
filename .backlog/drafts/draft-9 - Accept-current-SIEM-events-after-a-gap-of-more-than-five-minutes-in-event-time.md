---
id: DRAFT-9
title: Accept current SIEM events after a gap of more than five minutes in event time
status: Draft
assignee: []
created_date: '2026-12-26T21:54:08Z'
labels:
  - sweep-2026-12b
  - implicit-states
  - needs-owner
dependencies: []
references:
  - labs/siem/model.mjs:4
  - labs/siem/model.mjs:99
  - labs/siem/model.mjs:123
  - labs/siem/server.mjs:39
  - docs/labs/siem.md:58
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMPLICIT STATES AND UNWRITTEN RULES | Damage: medium | Risk of the fix: medium | Disproof pass: narrowed

The SIEM lab limits how far one event may move its clock, so one bad timestamp cannot poison it. The limit compares event times, so after a long enough gap every event carrying the real time is refused.

How it gets there:

1. An event is accepted and sets the newest event time (`labs/siem/model.mjs:123`).
2. No event arrives until the real time is more than 300,000 ms past that value.
3. A current event is rejected as `time-jump` and does not move the clock (`labs/siem/model.mjs:99`).
4. Each later current event fails the same way, and the gap grows.

Enforced today: the rule itself is in app code. No code handles the idle case, and `docs/labs/siem.md:58` mentions it without giving a recovery. The server already refuses events more than five minutes ahead of its own clock (`labs/siem/server.mjs:39`).

Who notices and how it recovers: the sender, through a 409 reply. It recovers only if delayed events, or the page's clamped sample times, bridge the gap in steps of five minutes or less.

Second reader: narrowed the claim. Five minutes of silence on the wall clock is not decisive by itself, because an accepted event may already be up to five minutes ahead. Real delayed events can also bridge the gap, so inventing events is not the only way out. With current-only events the stall is real: in a scratch run, three current events in a row were refused.

Replay compares outcomes exactly (`labs/siem/model.mjs:118`), so changing the rule without a version would make old logs unloadable. The open SIEM record size task (RPLAB-38) also changes the stored format, so settle the version number together. `labs/siem/e2e.sh:136-138` asserts the current rejection and must change.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: for new events, drop the jump rejection and rely on the existing server clock check, and store a rule version so old logs replay with their original outcomes.

Damage prevented: The detector does not reject live events after a quiet spell.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 After six minutes without events, a current-time event is accepted
- [ ] #2 An event more than five minutes ahead of the server clock is still refused
- [ ] #3 A log written before the change still loads with its original outcomes
<!-- AC:END -->
