---
id: DRAFT-25
title: Let the explorer recognize a repeated event submission
status: Draft
assignee: []
created_date: '2026-12-26T21:54:38Z'
labels:
  - sweep-2026-12b
  - retries-races
  - needs-owner
dependencies: []
references:
  - app/server.js:86
  - app/server.js:97
  - app/public/app.js:332
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
RETRIES AND RACES | Damage: low | Risk of the fix: low | Disproof pass: survives

Sending the same submission twice after a lost reply should count as one event. The explorer creates a new ID inside each request, so both copies look like different events. The docs describe this behavior openly, so it is a limit of the lab rather than a hidden fault.

How it gets there:

1. A client posts an event. The server gives it a fresh random ID (`app/server.js:96-98`) and stores it.
2. The reply is lost or times out.
3. The client posts the same body again. The route accepts no ID from the client (`app/server.js:281-290`), so a second ID is created.
4. Both records are stored and each is counted (`app/server.js:181-195`).

Enforced today: nowhere on the server. The page blocks overlapping clicks (`app/public/app.js:331-354`) and the timeout message says to search before retrying. Command-line clients have no safe retry.

Who notices and how it recovers: only someone who searches for the event and sees two. The extra demo event ages out with the 6-hour retention.

Second reader: checked the idempotent producer, the row keys and the page guard. The producer removes only its own network retries, and `docs/explanation/telemetry-and-delivery.md:7-11` says so. None of them prevents a second request. This was traced by reading and not run.

Outline of the failing test: with a ready explorer, post the same body and ID twice and assert that one event is counted. Today there are two. The open task about repeated IDs (RPLAB-43) requires every stored record to stay visible, so the two changes must agree.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is. If it goes ahead, also decide whether the explorer should keep showing duplicate submissions as a teaching point.

Smallest change: accept a submission ID from the client, use it as the event ID, and have the consumer count each ID once while still listing every stored record.

Damage prevented: Retrying a submission after a lost reply no longer counts as a second event.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The repeated-post test passes: sending the same body and ID twice counts one event
- [ ] #2 Both stored records remain visible as separate rows by partition and offset
- [ ] #3 Two submissions with different IDs count as two events
<!-- AC:END -->
