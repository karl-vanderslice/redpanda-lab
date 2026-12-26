---
id: DRAFT-15
title: >-
  Restart the shared lab broker after a crash and say when the app needs a
  restart too
status: Draft
assignee: []
created_date: '2026-12-26T21:54:18Z'
labels:
  - sweep-2026-12b
  - half-finished
  - needs-owner
dependencies: []
references:
  - labs/common/compose.yml:7
  - labs/common/compose.yml:25
  - labs/run:104
  - labs/run:105
  - labs/pos/server.mjs:100
  - labs/iot/server.mjs:111
  - labs/bitcoin/server.mjs:91
  - labs/activity/server.mjs:38
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
HALF-FINISHED WORK | Damage: low | Risk of the fix: low | Disproof pass: narrowed

A shared lab should come back after its broker crashes. The app container restarts when it exits, but the broker has no restart policy and has a 1 GB memory limit, so it stays stopped.

How it gets there:

1. The broker process is killed, for example by its memory limit. `labs/common/compose.yml:2-30` has no restart policy.
2. An app waiting for an acknowledgment may mark the write unknown and refuse further work while staying alive, for example trading (`labs/trading/src/main.rs:451-465`).
3. The user runs the normal start command. It starts the broker and can leave an unchanged running app as it is.
4. The start command waits for an app that never becomes ready and times out (`labs/run:104-105`).

Enforced today: nowhere for the broker. The explorer brokers do restart automatically (`compose.yml:3`).

Who notices and how it recovers: the user, through the page message or a 503 health reply. Recovery is to start the broker and, in some cases, restart the app.

Second reader: narrowed the claim. A consumer crash can also exit the app, which then restarts and replays by itself (`labs/common/log.mjs:34-39`). A separate app restart is needed only when the fault stuck, the app stayed alive and Compose reused it. It is not inevitable in every lab, and in agent chat only the scheduled path behaves this way. No containers were run.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: give the shared broker the same restart policy as the explorer brokers, and have the start command name the restart command when an app is refusing work instead of only timing out. Keep the broker's exit visible in status output.

Damage prevented: A lab does not stay down until someone works out which of two parts needs restarting.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 When the broker process dies in a shared lab, the broker comes back without a command
- [ ] #2 Starting a lab whose app is refusing work names the restart command
- [ ] #3 Status output shows that the broker restarted
<!-- AC:END -->
