---
id: DRAFT-4
title: Let the point-of-sale lab replay sales made at old prices
status: Draft
assignee: []
created_date: '2026-12-26T21:54:02Z'
labels:
  - sweep-2026-12b
  - sources-of-truth
  - needs-owner
dependencies: []
references:
  - labs/pos/model.mjs:4
  - labs/pos/server.mjs:40
  - labs/pos/server.mjs:90
  - labs/pos/public/app.js:7
  - labs/pos/public/app.js:76
  - labs/pos/public/index.html:19
  - labs/common/log.mjs:34
  - labs/pos/e2e.sh:48
priority: medium
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
MULTIPLE SOURCES OF TRUTH | Damage: medium | Risk of the fix: low | Disproof pass: survives

A past sale should keep the price it was made at. Each sale does store its prices, but replay recalculates them from today's catalog and requires an exact match, so one price edit makes the app reject its retained history. The page also has two hand-written copies of the prices. All copies agree today: 350, 725 and 225 cents.

How it gets there:

1. A coffee sale is recorded at 350 cents. The record carries schema 1 and no catalog version (`labs/pos/server.mjs:90`).
2. Someone changes the price in `labs/pos/model.mjs:4-6` and starts the lab again.
3. Replay recalculates the sale from the new catalog (`labs/pos/model.mjs:41-47`) and compares it with the stored one (`labs/pos/server.mjs:40`).
4. They differ, the log consumer fails and the process exits (`labs/common/log.mjs:34-39`). Its restart policy repeats this.

Enforced today: app code, by a strict comparison with the wrong reference. `labs/pos/e2e.sh:48` pins current prices but never replays an old-price sale. The page totals from its own constant (`labs/pos/public/app.js:7,76`).

Who notices and how it recovers: the user, because the lab does not start. Restoring the exact old prices recovers it. The history itself is not erased unless someone disposes of the lab.

Second reader: looked for a branch that accepts a historical price, a catalog version or a bypass, and found none. In a scratch copy of the model with coffee at 375 cents, the lab's own comparison rejected the old sale. The full app was not run.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: on replay, check the stored line prices and their arithmetic instead of recalculating them from the current catalog, and have the page read prices from the catalog the server already sends.

Damage prevented: A price change does not lock the lab out of its own sales history.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A ledger with a 350-cent coffee sale replays after the catalog price becomes 375
- [ ] #2 The old receipt still shows 350 cents
- [ ] #3 A stored sale whose total does not match its lines is still rejected
- [ ] #4 The page takes its prices from the server catalog
<!-- AC:END -->
