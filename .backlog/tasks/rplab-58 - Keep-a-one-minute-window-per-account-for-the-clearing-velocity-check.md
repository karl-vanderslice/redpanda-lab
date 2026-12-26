---
id: RPLAB-58
title: Keep a one-minute window per account for the clearing velocity check
status: To Do
assignee: []
created_date: '2026-12-25T19:01:58Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/clearing/model.mjs:56
priority: low
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: low | Risk: low

Screening a transfer copies and filters every transfer ever made to count the last 60 seconds. Startup replay repeats this for each record, so replay time grows with the square of history. The first pass quoted 490x for the check alone; measured over a whole replay the gain is 3x to 8x.

Evidence:
- full replay of mixed commands, original -> prototype: 5,000: 114 -> 37 ms; 20,000: 461 -> 143 ms; 40,000: 2,545 -> 313 ms (node clr.mjs, real model code)
- the check alone over 20,000 transfers: 2,400 -> 4.9 ms (first pass)
- final state equal over 8,000 random transfer, review and clear commands; the unmodified e2e script passes, including its velocity edge cases
- labs/clearing/model.mjs:52 already refuses decision times that go backward
- labs/clearing/model.mjs:56

**Win:** Whole replay of 40,000 commands: 2,545 -> 313 ms (8.1x, measured prototype); 20,000: 461 -> 143 ms (3.2x).

**Risk:** low. Counts feed the hold rule. State matched the original on random streams and the e2e velocity checks pass.

**Direction:** Keep recent decision times per source account and drop entries older than the window; decision times are already forced to be in order.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: Whole replay of 40,000 commands: 2,545 -> 313 ms (8.1x, measured prototype); 20,000: 461 -> 143 ms (3.2x)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Replaying 40,000 mixed commands takes under 0.5 s
- [ ] #2 recentCount equals the full scan on a random transfer stream
<!-- AC:END -->
