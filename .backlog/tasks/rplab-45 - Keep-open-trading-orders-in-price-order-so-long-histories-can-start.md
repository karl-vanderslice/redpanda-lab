---
id: RPLAB-45
title: Keep open trading orders in price order so long histories can start
status: To Do
assignee: []
created_date: '2026-12-25T19:01:15Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/trading/src/main.rs:158
  - labs/trading/src/main.rs:204
  - labs/trading/src/main.rs:260
  - labs/trading/src/main.rs:365
priority: medium
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: medium | Risk: low

Each order scans and sorts every order ever placed, and startup replay repeats the scan to check every record. Replay gets one 45-second limit, so on this busy machine a history of about 45,000 orders used it up on matching alone. The lab would then report a timeout and never become ready (inferred from the code; the full server was not run).

Evidence:
- replay with the lab's own apply() and effects(), 50,000 open orders: original reached 45,189 in 45.00 s, prototype finished all in 0.63 s
- 50,000 filled orders: original reached 41,554 in 45.03 s, prototype finished in 0.60 s
- 20,000 orders: 4.54 -> 0.18 s open, 3.97 -> 0.23 s filled; 10,000: 0.73 -> 0.19 s and 0.87 -> 0.12 s
- 30,000 random buys, sells and cancels plus 1,930 broker duplicates: identical records and identical state
- labs/trading/src/main.rs:365 sets the 45-second limit

**Win:** Replay of 50,000 orders: over 45 s (unfinished, at the startup limit) -> 0.63 s (measured prototype of the lab's reducer).

**Risk:** low. No record or API change, and replay still recomputes every match and refuses a mismatch. The set must be updated wherever an order changes, which is three places. The trading e2e script was not run because it needs the broker's HTTP proxy.

**Direction:** Keep a sorted set of open orders per commodity and side, updated by one helper after each order change, and walk it from the best price. Leave the replay check, record format and API as they are.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: Replay of 50,000 orders: over 45 s (unfinished, at the startup limit) -> 0.63 s (measured prototype of the lab's reducer)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Replaying 50,000 orders takes under 2 s of CPU
- [ ] #2 Random buy, sell and cancel streams give the same records and state as the scan
- [ ] #3 labs/trading/e2e.sh passes unchanged
<!-- AC:END -->
