---
id: RPLAB-44
title: Stop a malformed agent-messaging event from blocking the valid one after it
status: To Do
assignee: []
created_date: '2026-12-25T19:01:11Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/agent-messaging/state.mjs:18
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: medium | Risk: low

The agent-messaging lab marks an event ID as seen before it checks that the event is valid. If a malformed event arrives with a valid ID, it is rejected, and the correct event with that ID is then dropped as a duplicate. The task or step in it never appears.

Evidence:
- `labs/agent-messaging/state.mjs:18-24`: `seen.add(event.eventId)` runs first, and the checks that raise `rejected` run after it.
- Replay reads the same log in the same order, so a restart gives the same wrong result (inferred from the code).
- Severity from the checking pass: high.

**Limits:** the lab itself writes valid events, so this needs a malformed record from an outside producer. It was found by reading and confirmed by a second reading, not reproduced.

**Risk:** low. Real duplicates must still be counted and ignored.

**Direction:** record the ID only once the event has been accepted.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: valid event after a malformed one with the same ID: dropped as duplicate -> applied

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A malformed event followed by a valid event with the same ID leaves the valid event applied
- [ ] #2 A true duplicate of an accepted event is still ignored and counted
- [ ] #3 labs/agent-messaging/e2e.sh passes unchanged
<!-- AC:END -->
