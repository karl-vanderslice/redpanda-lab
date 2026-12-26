---
id: RPLAB-50
title: Write a report and stop the containers when the explorer test aborts early
status: To Do
assignee: []
created_date: '2026-12-25T19:01:32Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - tests/e2e.sh:21
  - tests/e2e.sh:105
  - tests/e2e.sh:137
  - tests/e2e.sh:170
  - scripts/e2e:8
  - scripts/e2e:45
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: medium | Risk: low

The explorer end-to-end script runs its cleanup only when it calls `finish` itself. Under `set -e`, a plain command that fails ends the script without that call. No report is written and the lab containers keep running.

Evidence:
- `tests/e2e.sh:21-48` defines `finish`, which writes the report and runs `lab down` on failure. The file installs no `trap`.
- Lines 105, 137 and 170 are plain commands that can fail, for example `before=$(stats | jq .produced)` when the app cannot be reached.
- `scripts/e2e:45` installs `trap finish EXIT` for the other labs, but `scripts/e2e:8` hands the explorer to this script before that line.
- Severity from the checking pass: medium.

**Limits:** found by reading and confirmed by a second reading, not reproduced.

**Risk:** low. `finish` ends with `exit`, so a trap must be cleared inside it, as `scripts/e2e` already does.

**Direction:** install the same exit trap here.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: early abort: no report and containers left running -> report written, containers stopped

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 When the app is unreachable mid-run, the script writes a report with a non-zero exit status
- [ ] #2 After such an abort no explorer lab containers are left running
- [ ] #3 A passing run writes one report and exits 0 as before
<!-- AC:END -->
