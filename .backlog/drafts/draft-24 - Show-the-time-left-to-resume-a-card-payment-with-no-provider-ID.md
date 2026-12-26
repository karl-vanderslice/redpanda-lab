---
id: DRAFT-24
title: Show the time left to resume a card payment with no provider ID
status: Draft
assignee: []
created_date: '2026-12-26T21:54:37Z'
labels:
  - sweep-2026-12b
  - half-finished
  - needs-owner
dependencies: []
references:
  - labs/pos/server.mjs:122
  - labs/pos/server.mjs:123
  - labs/pos/server.mjs:127
  - labs/pos/server.mjs:154
  - labs/pos/e2e.sh:115
  - labs/pos/public/app.js:158
  - labs/pos/server.mjs:182
  - labs/pos/public/app.js:176
priority: low
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
HALF-FINISHED WORK | Damage: low | Risk of the fix: low | Disproof pass: narrowed

If the point-of-sale app dies during a card payment, a person must press Resume so nothing is charged twice. For an attempt with no known provider ID, Resume stops working after 23 hours, and nothing warns that the limit is near.

How it gets there:

1. A card payment is requested and its attempt is recorded, which starts the clock (`labs/pos/server.mjs:123`).
2. The app dies before the result is recorded (`labs/pos/server.mjs:127`), so no provider ID is known locally.
3. After restart the operation waits for Resume.
4. At 23 hours Resume refuses and tells the user to reconcile in the sandbox dashboard (`labs/pos/server.mjs:122`).

Enforced today: app code enforces the cutoff, and `docs/labs/pos.md:110-112` explains it. Nothing shows the time remaining.

Who notices and how it recovers: someone looking at the page, which offers Resume. After the cutoff they must search the provider's sandbox dashboard by hand.

Second reader: narrowed the claim. Unsettled operations are already counted on the page (`labs/pos/public/app.js:176`) and in the metrics (`labs/pos/server.mjs:182`). Cash sales, requests that never reached an attempt and payments with a known provider ID do not face the deadline. Only the approaching cutoff is not shown.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: beside the existing count, show the time left on the oldest attempted card operation without a provider ID, on the page and in the health response. Keep Resume manual and do not make health fail on it.

Damage prevented: A payment that one press could resolve does not turn into a manual dashboard search.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 With one attempted card payment and no provider ID after restart, the page and health response show its remaining time
- [ ] #2 Cash sales and payments with a known provider ID show no deadline
- [ ] #3 The health status stays ready while such a payment is waiting
<!-- AC:END -->
