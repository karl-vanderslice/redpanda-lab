---
id: DRAFT-22
title: Fail the lab checks when a saved path, project or topic name changes silently
status: Draft
assignee: []
created_date: '2026-12-26T21:54:35Z'
labels:
  - sweep-2026-12b
  - deploy-safety
  - needs-owner
dependencies: []
references:
  - labs/run:22
  - labs/sovereignty/lab:13
  - labs/terraform/lab:15
  - scripts/check:1
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DEPLOY SAFETY | Damage: low | Risk of the fix: low | Disproof pass: survives

Retained labs are found only through names that shell code derives: state directories, container project names and topics. Changing one should be a deliberate step that says what happens to existing labs. No check notices such a change.

How it gets there:

1. Someone changes a derived name, such as a state directory (`labs/run:21-24`) or a topic (`labs/run:91-103`).
2. The check command covers syntax, lint, packages and docs and has no assertion on these names (`scripts/check:10-46`). It passes.
3. The next start finds no saved state under the new name, or creates the missing topic (`labs/run:99-103`).
4. The lab starts empty or at a new address, while the old records remain under the old name.

Enforced today: nowhere in the checks. One rename kept the old names by hand (`labs/sovereignty/lab:12-16`), and one topic change was documented as a new history (`docs/labs/sports.md:108`).

Who notices and how it recovers: the user, when a lab looks empty. Recovery is to find the old name and move or point to it.

Second reader: looked for a general rename check in CI, the check script and the Terraform check and found none. The explorer test uses a fixed project name but does not compare it with an earlier one. No orphaned state exists today.

Changes this pattern would have flagged: `ece4321`, November 13, 2026, which moved the state directory without migration, and `139218c`, October 14, 2026, which renamed the sports topic. It would have passed `6ad7159`, which kept its names.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: record the expected names for a fixed sample checkout path in one small file, compare them in the check command, and require a change to that file to say how existing labs are handled.

Damage prevented: A rename or move cannot silently disconnect retained labs from their ports, state or records.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Changing a state directory, project prefix, volume or topic name fails the check until the expected list is updated
- [ ] #2 The failure text asks for a migration, a fallback or a documented new history
- [ ] #3 The check passes on current names without a broker
<!-- AC:END -->
