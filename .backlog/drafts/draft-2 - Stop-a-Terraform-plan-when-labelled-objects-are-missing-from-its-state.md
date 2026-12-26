---
id: DRAFT-2
title: Stop a Terraform plan when labelled objects are missing from its state
status: Draft
assignee: []
created_date: '2026-12-26T21:54:00Z'
labels:
  - sweep-2026-12b
  - deploy-safety
  - needs-owner
dependencies: []
references:
  - labs/terraform/lab:15
  - labs/terraform/lab:196
  - labs/terraform/lab:216
  - labs/terraform/main.tf:104
  - labs/terraform/lab:246
  - labs/terraform/lab:256
  - labs/terraform/lab:167
  - labs/terraform/main.tf:80
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DEPLOY SAFETY | Damage: medium | Risk of the fix: medium | Disproof pass: survives

Terraform state should list every Podman object the lab owns. Two paths break that, and the wrapper plans anyway: the state directory moved without a migration, or an apply died after creating an object and before saving it. No lab state exists on this machine today.

How it gets there:

1. Moved state: a cluster was created by a wrapper older than November 13. The new default directory (`labs/terraform/lab:15-16`) is empty, and nothing reads or mentions the old one. A rollback has the same problem in reverse.
2. Interrupted apply: `labs/terraform/lab:246` runs Terraform, which creates a fixed-name object (`labs/terraform/main.tf:80,113,177`) and is killed before the local state write.
3. In both cases the port check skips ports held by this project's own containers (`labs/terraform/lab:196-215`), and `make_plan` (`labs/terraform/lab:216-221`) never compares labelled objects with the state.
4. The plan proposes creating objects that already exist. A destroy cannot remove what it does not know, and then refuses to finish because leftovers remain (`labs/terraform/lab:253-260`).

Enforced today: only after a destroy, by the leftover check. Nothing checks before a plan, and no command adopts or removes a leftover.

Who notices and how it recovers: the operator, when an apply or destroy fails. Recovery is manual: find the old state directory, or import or remove the object with Podman or Terraform directly.

Second reader: checked the locks, plan hashes, approval steps, status, drift and the test command. Only the test refuses existing resources (`labs/terraform/e2e.sh:13-22`), and `docs/labs/terraform.md:84` advises inspecting and planning again. No live apply was run, so the name conflict on apply is inferred from the fixed names.

Change that opened the first path: `ece4321`, November 13, 2026, `feat(labs): keep durable lab state in the primary checkout`. Pattern for a CI check: a changed default path for saved state with no lookup of the former path and no stop when resources exist.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: before planning, compare labelled containers, volumes and networks with the state and stop on any that are missing, naming them and both state directories. Add one reviewed command that imports or removes exactly those objects and never removes a volume without saying so.

Damage prevented: A running cluster is not split from its Terraform state, which would leave it impossible to update or remove with the lab's own tool.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 With labelled resources and no state file, plan exits nonzero before writing a plan and names both the current and former state directories
- [ ] #2 With one labelled container absent from an existing state, plan names that container
- [ ] #3 The recovery command clears the named object and a following destroy finishes
- [ ] #4 A first plan with no labelled resources, and a plan with matching state, still work
<!-- AC:END -->
