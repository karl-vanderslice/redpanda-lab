---
id: RPLAB-42
title: Stop redrawing unchanged clearing lists and show the latest 100 rows
status: To Do
assignee: []
created_date: '2026-12-25T19:01:05Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/clearing/public/app.js:78
  - labs/clearing/public/app.js:85
  - labs/clearing/public/app.js:158
  - labs/trading/public/app.js:152
  - labs/trading/public/app.js:178
priority: high
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: high | Risk: low

The clearing page rebuilds every transfer and ledger row every 3 seconds, even when nothing changed. With 5,000 records the browser is busy for 1.6 of every 3 seconds, before any network cost. The trading page has the same habit every 2 seconds.

Evidence:
- clearing, 5,000 records, headless Chromium 158: 1,606.9 -> 54.7 ms main-thread time per idle poll, 1,427.2 -> 99.0 ms per changed poll, 215,502 -> 3,469 page nodes
- clearing, 500 records: 172.1 -> 10.2 ms idle, 147.0 -> 54.4 ms changed
- trading, 5,000 records, similar prototype without a show-all button: 627 -> 24 ms idle, 619 -> 154 ms changed
- after pressing show all, the 500-record page text is identical to the original (same hash)
- labs/clearing/public/app.js:78 and :85 rebuild all rows; :158 polls every 3 s

**Win:** Clearing at 5,000 records: 1,606.9 -> 54.7 ms per idle poll (29x), 1,427.2 -> 99.0 ms per changed poll (14x), measured prototype.

**Risk:** low. Older rows sit behind one button, so browser find-in-page misses them until it is pressed. Fault text must still update when the offset does not. At 500 records or fewer a changed poll gains under 3x.

**Direction:** Skip the list rebuild when the log offset, readiness and view are unchanged. Show the latest 100 transfers and entries, with a button that states the totals and shows all.

The trading page has the same habit and is part of this item.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: Clearing at 5,000 records: 1,606.9 -> 54.7 ms per idle poll (29x), 1,427.2 -> 99.0 ms per changed poll (14x), measured prototype

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An idle poll with 5,000 records uses under 100 ms of main-thread time
- [ ] #2 Show all lists every transfer and entry in the same order as today
- [ ] #3 A fault or lost connection still shows when no record changed
<!-- AC:END -->
