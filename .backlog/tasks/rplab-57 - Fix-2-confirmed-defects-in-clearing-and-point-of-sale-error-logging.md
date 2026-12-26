---
id: RPLAB-57
title: Fix 2 confirmed defects in clearing and point of sale error logging
status: To Do
assignee: []
created_date: '2026-12-25T19:01:54Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/clearing/server.mjs:42
  - labs/pos/server.mjs:98
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: low | Risk: low

When a ledger write fails in the clearing or point of sale lab, the lab stops accepting writes and shows a general message, but the real cause is thrown away. Nobody can tell afterward whether it was a timeout, a broker fault or a bug.

Defects:
- `labs/clearing/server.mjs:42-47`: a bare `catch` drops the append error. The request handler (94-97) does not log unexpected 500 errors, and the shutdown handlers (105-106) only set an exit code.
- `labs/pos/server.mjs:98-103`: a bare `catch` drops the append error. The request handler (186-191) and the shutdown handlers do not log their errors either.

Both were rated low severity by the checking pass. They were confirmed by reading, not reproduced. The sibling labs log the same failures with `console.error`.

**Risk:** low, with one trap. The point of sale lab deliberately never logs provider responses or secrets (comment at `labs/pos/server.mjs:187`), so log only an error name or code there.

**Direction:** log a safe one-line cause at each of these places.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: ledger faults with a logged cause: 0 of 2 labs -> 2 of 2

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A failed or timed-out append writes one log line with its cause in both labs
- [ ] #2 An unexpected 500 and a failed shutdown each write a log line in both labs
- [ ] #3 No provider response body or credential appears in the point of sale log
<!-- AC:END -->
