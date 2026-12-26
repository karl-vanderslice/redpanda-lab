---
id: DRAFT-20
title: Reject clearing decisions dated far ahead of the clock
status: Draft
assignee: []
created_date: '2026-12-26T21:54:33Z'
labels:
  - sweep-2026-12b
  - implicit-states
  - needs-owner
dependencies: []
references:
  - labs/clearing/model.mjs:15
  - labs/clearing/model.mjs:52
  - labs/clearing/model.mjs:112
  - labs/clearing/server.mjs:60
  - labs/clearing/public/app.js:109
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMPLICIT STATES AND UNWRITTEN RULES | Damage: low | Risk of the fix: low | Disproof pass: narrowed

Decision time in the clearing lab should move forward roughly with real time, or with a controlled test time. The lab accepts any time from the last decision up to the largest date JavaScript allows, and later decisions may not be earlier.

How it gets there:

1. A transfer with a far-future `decisionAt` passes the range check (`labs/clearing/model.mjs:15`).
2. The server evaluates and appends it (`labs/clearing/server.mjs:60`).
3. It becomes the last decision time, also after replay (`labs/clearing/model.mjs:112`).
4. A present-time transfer, review or clearing is refused with 409 (`labs/clearing/model.mjs:52`). The page continues by adding one millisecond each time (`labs/clearing/public/app.js:109`), so its transfers fall in one minute and can be held by the per-account velocity rule.

Enforced today: nowhere. `docs/labs/clearing.md:108` says the test clock is untrusted but does not mention the lockout. The SIEM lab has the missing check (`labs/siem/server.mjs:39`).

Who notices and how it recovers: the caller, through a 409 reply. It clears when real time catches up, or by sending later decisions with an equal or higher time.

Second reader: narrowed the claim. Equal times are accepted, so even at the maximum date the API can still release or clear held money. Only the page runs out of valid times. The ledger and reserves are not frozen for good.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: in the server's submit path, refuse a `decisionAt` more than five minutes ahead of the server clock before publishing, and leave replay alone so old logs still load.

Damage prevented: One mistyped time does not block correctly dated decisions in the clearing lab.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A decision dated a year ahead returns 400 and writes nothing
- [ ] #2 A normal decision right after it succeeds
- [ ] #3 Existing logs still replay and the clearing end-to-end test passes
<!-- AC:END -->
