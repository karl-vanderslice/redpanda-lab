---
id: DRAFT-17
title: Write lab port and settings files by rename so a kill cannot leave them empty
status: Draft
assignee: []
created_date: '2026-12-26T21:54:29Z'
labels:
  - sweep-2026-12b
  - half-finished
  - needs-owner
dependencies: []
references:
  - lab:41
  - lab:72
  - labs/run:31
  - labs/run:80
  - labs/sovereignty/lab:22
  - labs/sovereignty/lab:62
  - labs/terraform/lab:50
  - labs/terraform/lab:61
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
HALF-FINISHED WORK | Damage: low | Risk of the fix: low | Disproof pass: narrowed

A saved port or settings file should be absent or complete. The labs write directly into the final file, so a kill or a full disk during the first start can leave it empty.

How it gets there:

1. The first `up` finds free ports (`labs/run:65`).
2. It writes the port file in place (`labs/run:80`, `lab:72`, `labs/sovereignty/lab:62`). A kill lands after the file is created and before its content is written.
3. The next command finds the file and reads an empty value (`labs/run:31`).
4. It exits with status 1 and no output. For Terraform, an empty settings file is reported as a mismatch with the checkout (`labs/terraform/lab:50`), which points at the wrong cause.

Enforced today: nowhere. The code tests that the file exists, not that it has content. The Terraform inputs file already uses write then rename (`labs/terraform/lab:176-177`).

Who notices and how it recovers: the user, through a silent failure or a misleading message. Deleting the empty file fixes it.

Second reader: narrowed the claim. These files are written only on first setup, so no running lab's valid file is replaced. Terraform help still works with empty settings, and an empty fingerprint file blocks only later commands. The silent exit was reproduced with an empty file. The window is very short and no real case was found.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: write each file beside its target and rename it, and report an empty port file by name.

Damage prevented: A lab is not blocked by an empty hidden file that no message mentions.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Killing the writer leaves either no file or a complete one
- [ ] #2 An empty port file produces a message naming the file
- [ ] #3 An empty Terraform settings file is reported as empty, not as a mismatch
<!-- AC:END -->
