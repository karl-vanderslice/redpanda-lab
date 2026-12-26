---
id: DRAFT-12
title: >-
  Derive the POS payment key from the operation so a lost log cannot cause a
  second charge
status: Draft
assignee: []
created_date: '2026-12-26T21:54:13Z'
labels:
  - sweep-2026-12b
  - half-finished
  - needs-owner
dependencies: []
references:
  - labs/pos/server.mjs:123
  - labs/pos/server.mjs:142
  - labs/common/compose.yml:7
  - docs/reference/tuning.md:7
  - labs/pos/providers.mjs:113
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
HALF-FINISHED WORK | Damage: low | Risk of the fix: low | Disproof pass: survives

The point-of-sale lab records an attempt before it calls the Stripe or Square sandbox, so a crash can be resolved safely. The broker acknowledges before data is on disk, so a power loss can remove that record after the provider accepted the payment. Only sandbox money is reachable.

How it gets there:

1. A card sale is stored with a random provider key (`labs/pos/server.mjs:142-144`), then the attempt is stored (`labs/pos/server.mjs:123`).
2. The provider accepts the payment (`labs/pos/server.mjs:124`).
3. The host loses power before the broker's data reaches disk. Brokers bypass fsync and use write caching (`docs/reference/tuning.md:7`).
4. After restart the log lacks the request. Submitting the same operation ID creates a new random key, and the provider can accept a second payment.

Enforced today: app code, by looking up the operation ID in the log. That cannot help once the record is gone.

Who notices and how it recovers: nobody. Resume needs the lost record. Stripe requests carry the operation ID as metadata, so a person who suspects a loss could search the dashboard.

Second reader: checked the startup log checks and the resume path. Startup rejects a missing beginning, not a missing end (`labs/common/log.mjs:24-27`), and nothing restores the key. No power cut or provider call was attempted, and the size of the loss window is unknown.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: derive the provider key from a ledger identity and the operation ID instead of a random value, still in UUID form because replay requires it (`labs/pos/server.mjs:42`). The ledger identity must survive the loss but change on a deliberate reset. State in `docs/labs/pos.md` that the attempt record can be lost in a power failure.

Damage prevented: A resubmitted sandbox payment is recognized by the provider even when the local record was lost.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Submitting the same operation ID again after the end of the log is lost sends the same provider key
- [ ] #2 After a deliberate reset, a reused operation ID gets a different key
- [ ] #3 The point-of-sale guide states the power-loss limit
<!-- AC:END -->
