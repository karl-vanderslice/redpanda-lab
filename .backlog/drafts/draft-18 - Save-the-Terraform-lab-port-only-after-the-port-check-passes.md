---
id: DRAFT-18
title: Save the Terraform lab port only after the port check passes
status: Draft
assignee: []
created_date: '2026-12-26T21:54:31Z'
labels:
  - sweep-2026-12b
  - implicit-states
  - needs-owner
dependencies: []
references:
  - labs/terraform/lab:61
  - labs/terraform/lab:64
  - labs/terraform/lab:212
  - labs/terraform/lab:220
  - labs/terraform/lab:261
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMPLICIT STATES AND UNWRITTEN RULES | Damage: low | Risk of the fix: low | Disproof pass: survives

When the default port is busy, the Terraform lab tells the user to choose another before the first plan. The busy port has already been saved by then, so the next run refuses the change.

How it gets there:

1. The first plan writes `settings.json` with the default port (`labs/terraform/lab:61`).
2. `make_plan` then runs the port check, which fails and advises setting `LAB_TF_PORT_BASE` (`labs/terraform/lab:211-220`).
3. The user plans again with that variable set.
4. The wrapper refuses, because the port is persisted (`labs/terraform/lab:64`).

Enforced today: app code, in the wrong order: the choice is saved before it is known to be usable.

Who notices and how it recovers: the user, at once. Freeing the original port works. Changing the port requires planning and applying a destroy of nothing, which is the only path that removes the saved choice (`labs/terraform/lab:253-261`).

Second reader: looked for a rollback of the saved choice when the check fails and found none. Copied settings and collision checks, run in scratch with synthetic listeners, failed on the first plan and again on the retry with a new port. Podman and Terraform were not run.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: when no settings exist, run the port check before writing `settings.json`.

Damage prevented: The advice in the busy-port message works the first time.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 With the default port busy, plan fails and leaves no `settings.json`
- [ ] #2 Planning again with a free `LAB_TF_PORT_BASE` succeeds
- [ ] #3 After a successful first plan, changing the port is still refused
<!-- AC:END -->
