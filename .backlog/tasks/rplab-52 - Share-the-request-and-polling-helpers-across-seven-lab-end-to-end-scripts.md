---
id: RPLAB-52
title: Share the request and polling helpers across seven lab end-to-end scripts
status: To Do
assignee: []
created_date: '2026-12-25T19:01:39Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/clearing/e2e.sh:16
  - labs/event-log/e2e.sh:11
  - labs/inventory/e2e.sh:10
  - labs/iot/e2e.sh:12
  - labs/logistics/e2e.sh:10
  - labs/siem/e2e.sh:13
  - labs/pos/e2e.sh:15
priority: medium
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: medium | Risk: low

Seven lab scenario scripts each define their own request, state, run or polling helpers. They repeat the ones in `labs/activity/e2e.sh:10-29`, so a fix to one, such as a timeout, has to be made in every copy.

Confirmed findings by pattern: repeated code 7. A second reading confirmed every location.

Locations:
- `labs/clearing/e2e.sh:16-38` (14 lines)
- `labs/event-log/e2e.sh:11-35` (18 lines)
- `labs/inventory/e2e.sh:10-24` (12 lines)
- `labs/iot/e2e.sh:12-37` (20 lines)
- `labs/logistics/e2e.sh:10-40` (18 lines)
- `labs/siem/e2e.sh:13-29` (12 lines)
- `labs/pos/e2e.sh:15-45` (14 lines)

**Win:** 108 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** low. Every assertion stays; only the helpers move. The scripts run through a node heredoc, so a shared helper needs an absolute import path. Timeouts and response shapes differ a little per lab. Running each script after the move reduces the risk.

**Direction:** Move the common helpers into one shared scenario module.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 108 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The seven scripts import one shared helper module and define no copies of it
- [ ] #2 All seven end-to-end scripts pass with the same assertions as before
<!-- AC:END -->
