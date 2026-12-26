---
id: DRAFT-11
title: Give lab tests their own containers so they cannot erase a lab in use
status: Draft
assignee: []
created_date: '2026-12-26T21:54:11Z'
labels:
  - sweep-2026-12b
  - retries-races
  - needs-owner
dependencies: []
references:
  - scripts/e2e:24
  - scripts/e2e:50
  - tests/e2e.sh:42
  - tests/e2e.sh:59
  - labs/run:28
  - labs/run:113
  - labs/terraform/e2e.sh:13
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
RETRIES AND RACES | Damage: low | Risk of the fix: low | Disproof pass: survives

A test should not touch a lab someone is using. `just test LAB` uses the same containers and volumes as `just up LAB` in the same checkout, and deletes them before and after the test. Lab records are fictional and documented as disposable, which keeps the damage low.

How it gets there:

1. A lab is running with records in it.
2. `just test LAB` calls `scripts/e2e:50`, which runs `down` before `up`. The same project name is used (`labs/run:21-22`).
3. `down` deletes the broker volumes (`labs/run:112-119`).
4. A second test of the same lab does the same to the first, because the lock covers one command, not the whole test (`labs/run:28`). The explorer test attaches to a running explorer and deletes it at the end (`tests/e2e.sh:59,193`).

Enforced today: a per-command lock and a warning in `docs/reference/commands.md:46`. Only the Terraform test refuses to run over existing resources (`labs/terraform/e2e.sh:13-20`).

Who notices and how it recovers: the user, when the records are gone. They cannot be recovered.

Second reader: checked project names, lock lifetime and the abort-cleanup task (RPLAB-50) and found no isolation. A reproduction with the real test script and a stub lab runner erased an earlier record and exited 0. No containers were used.

Outline of the failing test: start a lab and record one item, then start the test script twice, one second apart. Assert that the item still exists and neither run lost its own record. It fails today.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: give each test run its own project name and state directory and hold one lock for the whole run. If that is too much, refuse to start when owned containers, volumes or saved state exist.

Damage prevented: A test can no longer erase the records of a lab someone is using, or fail because another test ran.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The two-runs test passes: an existing record survives and neither run loses its own record, or the second run refuses without deleting anything
- [ ] #2 Records in a running lab survive a full test of the same lab in the same checkout
- [ ] #3 A failed test still cleans up its own containers and volumes
<!-- AC:END -->
