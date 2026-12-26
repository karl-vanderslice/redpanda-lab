---
id: DRAFT-13
title: Reuse saved lab ports from the old cache directory after an upgrade
status: Draft
assignee: []
created_date: '2026-12-26T21:54:14Z'
labels:
  - sweep-2026-12b
  - deploy-safety
  - needs-owner
dependencies: []
references:
  - lab:21
  - labs/run:23
  - labs/sovereignty/lab:15
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DEPLOY SAFETY | Damage: low | Risk of the fix: low | Disproof pass: survives

A lab should keep its address across an upgrade. The saved port block moved to a new directory without a migration, so the first start afterward picks a random block. Neither the old directory nor any saved port exists on this machine today.

How it gets there:

1. A lab was started before November 13, with its ports saved under the old cache directory.
2. The new wrapper looks only in the new directory (`lab:21-22`, `labs/run:23-24`, `labs/sovereignty/lab:15-16`).
3. It finds no file, picks a random block and saves it (`labs/run:64-80`).
4. Bookmarks stop working. Six labs keep an unresolved command in browser storage tied to the old address, for example `labs/bitcoin/public/app.js:7`, so the page no longer sees it. A rollback switches the address again.

Enforced today: nowhere. `CHANGELOG.md:5` says old state is not migrated but not what that means for a retained lab.

Who notices and how it recovers: the user, through a dead bookmark. The broker records survive and the old browser data is hidden, not erased. Setting `LAB_PORT_BASE` to the old value recovers it if the user knows it and the ports are free.

Second reader: looked for discovery from running containers, a fallback read and server-side recovery of the pending ID. None of them restores a response lost only in the browser.

Change: `ece4321`, November 13, 2026, `feat(labs): keep durable lab state in the primary checkout`. Pattern for a CI check: a changed state directory that does not read the former one.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: when the new port file is absent, read the old location once and save its value in the new place. Otherwise say that a new block was chosen for existing volumes.

Damage prevented: Retained labs keep their address, so the browser still holds the ID needed to resolve an uncertain command.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A port file in the old location is reused by the first `up` after the upgrade
- [ ] #2 With neither file present, `up` still allocates a random block
- [ ] #3 `down` removes the saved port from both locations
<!-- AC:END -->
