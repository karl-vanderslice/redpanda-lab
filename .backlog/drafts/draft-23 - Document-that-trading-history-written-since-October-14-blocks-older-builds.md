---
id: DRAFT-23
title: Document that trading history written since October 14 blocks older builds
status: Draft
assignee: []
created_date: '2026-12-26T21:54:36Z'
labels:
  - sweep-2026-12b
  - deploy-safety
  - needs-owner
dependencies: []
references:
  - labs/trading/src/main.rs:201
  - labs/trading/src/main.rs:276
  - labs/trading/e2e.sh:98
priority: low
type: docs
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DEPLOY SAFETY | Damage: low | Risk of the fix: low | Disproof pass: survives

The October 14 change made the trading exchange ignore the provisional sequence number inside a stored order when it replays. The new build can therefore store an order that the previous build rejects, and no document says so.

How it gets there:

1. The engine prepares an order with the next expected offset as its sequence (`labs/trading/src/main.rs:201`).
2. A record from outside the engine takes that offset first, so the order lands one later. The repository's own test creates this order of events (`labs/trading/e2e.sh:98-106`).
3. The current build accepts it on replay, because it leaves the sequence out of the comparison (`labs/trading/src/main.rs:268-276`).
4. After a rollback on the same volume, the old build recomputes the sequence, finds a mismatch and never becomes ready (`e969ccb^:labs/trading/src/main.rs:165,225-234,367-373`).

Enforced today: nowhere. The record schema number stayed at 1, and retention keeps the record until the lab is disposed of.

Who notices and how it recovers: the operator, when the old exchange never becomes ready. Rolling forward again recovers it with the history intact, and a fresh lab also works.

Second reader: checked whether the engine's own queue prevents the stale number. It does not when another writer is involved, although normal single-writer use never produces it. They also corrected the startup lines cited in the original finding. This was traced in source, not run.

Change: `e969ccb`, October 14, 2026, `fix(labs): harden replay, uncertainty and mutation origins`. Pattern for a CI check: replay acceptance rules change without a new record schema number.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: state in the trading guide that rolling back past this change needs a fresh lab or a roll forward, and say when the schema number must be raised.

Damage prevented: Someone rolling back knows beforehand that the old exchange may not start on the current history.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The trading guide names the rollback limit and the two ways out
- [ ] #2 The guide says when the record schema number must change
<!-- AC:END -->
