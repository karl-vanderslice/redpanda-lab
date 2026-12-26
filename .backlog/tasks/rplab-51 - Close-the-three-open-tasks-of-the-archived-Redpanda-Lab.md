---
id: RPLAB-51
title: Close the three open tasks of the archived Redpanda Lab
status: Done
assignee: []
created_date: '2026-12-25T19:01:35Z'
updated_date: '2026-12-26T15:07:02Z'
labels:
  - sweep-2026-12
  - backlog-triage
  - needs-owner
dependencies: []
references:
  - .backlog/tasks/rplab-13 - Add-a-Point-of-Sale-payment-lab.md
  - >-
    .backlog/tasks/rplab-27 -
    Run-and-record-the-extended-twelve-hour-polish-pass.md
  - >-
    .backlog/tasks/rplab-35 -
    Define-Redpanda-Lab-learning-outcomes-and-project-boundaries-with-Karl.md
  - /home/karl/Projects/.cache/sweep-2026-12-25/site/raw/p8/verdicts/misc.jsonl
priority: medium
type: task
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BACKLOG TRIAGE | Win: medium | Risk: low

The lab is archived and kept for reference, yet three tasks are still open. None can move forward without new work on the lab or credentials that nobody plans to provide.

- `RPLAB-13` (point of sale payment lab, In Progress): the only open criterion needs Stripe and Square test credentials. Suggested: close as out of scope.
- `RPLAB-27` (extended polish pass, In Progress): the release was published, and its only open criterion waits on `RPLAB-13`. Suggested: close as out of scope.
- `RPLAB-35` (learning outcomes and project boundaries, To Do): Karl's 11/13 answers made the lab reference-only, so there is nothing left to define. Suggested: close as stale.

A closing comment for each task is ready in `/home/karl/Projects/.cache/sweep-2026-12-25/site/raw/p8/verdicts/misc.jsonl`.

**Win:** 3 -> 0 open tasks, so the project stops showing up as unfinished work.

**Risk:** low. No code changes, and a closed task can be reopened.

**Decision for Karl:** on 11/13 he said to leave `RPLAB-13` and `RPLAB-27` open. Closing them reverses that, so he must approve or reject each closure.

Win: 3 -> 0 open tasks

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Karl has approved or rejected each listed closure
- [x] #2 Each approved task is closed with its prepared comment
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Closed 3 tasks: RPLAB-13, RPLAB-27 and RPLAB-35, archived with their prepared comments and Karl's approval of December 26, 2026 recorded on each. The first-pass interview document now says RPLAB-13 and RPLAB-27 were closed. No open task depends on them. Not verified and not planned: the optional Stripe and Square sandbox runs, which docs/labs/pos.md covers.
<!-- SECTION:FINAL_SUMMARY:END -->
