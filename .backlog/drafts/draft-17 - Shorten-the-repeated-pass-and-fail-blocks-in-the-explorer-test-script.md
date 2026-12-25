---
id: DRAFT-17
title: Shorten the repeated pass and fail blocks in the explorer test script
status: Draft
assignee: []
created_date: '2026-12-25T19:01:44Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - tests/e2e.sh:71
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: low | Risk: low

`tests/e2e.sh` repeats a five-line `if check; then pass X; else fail X; fi` block about 16 times, with each message typed twice. The same file already uses the two-line form `check || fail X; pass X` elsewhere.

Confirmed findings by pattern: repeated code 1. A second reading confirmed every location.

Locations:
- `tests/e2e.sh:71-212` (48 lines)

**Win:** 48 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** low. `fail` leaves through `finish`, so the control flow stays the same. The messages feed the written report and must not change.

**Direction:** Use the two-line form everywhere in the file.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 48 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 No five-line pass and fail block is left in tests/e2e.sh
- [ ] #2 A passing run's report lists the same results as before
<!-- AC:END -->
