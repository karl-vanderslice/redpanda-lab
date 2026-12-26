---
id: DRAFT-6
title: Replay saved event logs from the previous version in the lab checks
status: Draft
assignee: []
created_date: '2026-12-26T21:54:04Z'
labels:
  - sweep-2026-12b
  - deploy-safety
  - needs-owner
dependencies: []
references:
  - labs/common/log.mjs:36
  - labs/siem/model.mjs:118
  - scripts/check:1
  - scripts/e2e:50
  - labs/inventory/model.mjs:103
  - labs/activity/model.mjs:104
priority: medium
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DEPLOY SAFETY | Damage: medium | Risk of the fix: low | Disproof pass: survives

A new build should be able to read the history an earlier build wrote, or say clearly that it starts a new one. Most labs replay their full log and compare each stored outcome with what current code would decide, but no check replays a log from another version.

How it gets there:

1. Someone changes a decision rule, fixture or stored record shape and leaves the schema number and topic unchanged.
2. CI runs `just check`, which covers syntax, lint, packages and docs (`scripts/check:10-46`). It passes.
3. The end-to-end tests also pass, because they delete existing history first (`scripts/e2e:50-53`).
4. A lab with retained history starts the new build. The first differing outcome is fatal (`labs/siem/model.mjs:118`, `labs/inventory/model.mjs:103`, `labs/activity/model.mjs:104`), and the process exits (`labs/common/log.mjs:34-48`).

Enforced today: app code at startup only. Nothing checks compatibility before landing.

Who notices and how it recovers: the person who starts a retained lab after the change. They must go back to a compatible build or dispose of the history.

Second reader: looked for a previous-version input in CI, the check script and the trading lint and found none. Some tests restart an app, but compare one build with itself. The claim is a missing check, not that every retained log fails.

Changes this pattern would have caught: `e969ccb`, October 14, 2026, which relaxed trading replay with the schema still at 1, and `139218c`, October 14, 2026, which changed the sports catalog and was handled by hand. The open SIEM record size task (RPLAB-38) is the next change of this kind and does not cover this check.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: keep one small synthetic log per replaying lab, run it through the current reducer in the check command without a broker, and require a new schema number or topic when it no longer replays.

Damage prevented: A rule or format change cannot unknowingly leave a retained lab unable to start after an upgrade or rollback.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The check replays one saved log per covered lab without a broker
- [ ] #2 Changing a stored outcome field makes the check fail
- [ ] #3 A log written by current code also replays in the previous release's reducer, or the change declares a new schema number
<!-- AC:END -->
