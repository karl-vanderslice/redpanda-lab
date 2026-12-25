---
id: DRAFT-11
title: Evaluate all lab images in one Nix call in the check script
status: Draft
assignee: []
created_date: '2026-12-25T19:01:26Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - scripts/check:42
priority: medium
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: medium | Risk: low

scripts/check starts a new nix eval for each lab and loads the same package set every time. This is the main fixed cost I could measure in the local check.

Evidence:
- 14 separate uncached evaluations: 94.9 s wall, 21.7 s user CPU
- one evaluation of the same 14: 12.3 s wall, 2.4 s user CPU, identical derivation paths
- other measurements of mine ran during part of the 94.9 s, so wall time is inflated; CPU ratio is 9x
- scripts/check line with nix eval ... $lab_name-image.drvPath

**Win:** 94.9 -> 12.3 s wall (7.7x) and 21.7 -> 2.4 s CPU on an uncached revision; no gain when the revision is already cached.

**Risk:** low. A failure would name the first broken lab rather than stopping at that lab in the loop.

**Direction:** Collect the selected image names and evaluate them in one call after the per-lab static checks.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: 94.9 -> 12.3 s wall (7.7x) and 21.7 -> 2.4 s CPU on an uncached revision; no gain when the revision is already cached

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 just check runs one nix eval for the application images
- [ ] #2 A broken lab image still fails the check and is named in the output
<!-- AC:END -->
