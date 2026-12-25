---
id: DRAFT-18
title: Use one JSON reply helper in the trading server
status: Draft
assignee: []
created_date: '2026-12-25T19:01:48Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/trading/src/main.rs:440
  - labs/trading/src/main.rs:422
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: low | Risk: low

`handle()` in the trading server spells out the same JSON response call as a five to seven line block about nine times. The code that answers an already recorded order with a replay or a conflict is also written twice, once in the engine and once in the handler. The second finding overlaps the first range, so its lines are counted once.

Confirmed findings by pattern: repeated code 2. A second reading confirmed every location.

Locations:
- `labs/trading/src/main.rs:440-717` (28 lines)
- `labs/trading/src/main.rs:422-435,672-684` (0 lines)

**Win:** 28 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** low. The helper is used on every error path, so status codes and bodies must stay the same; `tests/http-routes.mjs` and `labs/trading/e2e.sh` check several of them. Both replay checks must stay, because a record from another producer can arrive while a job is queued. Only the reply is shared.

**Direction:** Add one small JSON reply helper and one replay-or-conflict reply.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 28 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All JSON replies in handle() go through one helper
- [ ] #2 Status codes and bodies are unchanged in tests/http-routes.mjs and labs/trading/e2e.sh
<!-- AC:END -->
