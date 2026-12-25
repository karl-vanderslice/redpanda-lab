---
id: DRAFT-12
title: Handle a JSON null record in the explorer consumer instead of failing on it
status: Draft
assignee: []
created_date: '2026-12-25T19:01:29Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - app/server.js:183
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: medium | Risk: low

The explorer's consumer guards against text that is not JSON, but not against the JSON value `null`. That value parses without an error, and the next line reads `event.createdAt` outside the `try`, so the message handler throws.

Evidence:
- `app/server.js:183-191`: `JSON.parse` is inside the `try`; `Date.parse(event.createdAt)` is after it.
- Text that is not JSON gets an `invalid.json` placeholder record and a counter, so this case was meant to be handled.
- A handler that throws does not finish its message. The consumer may therefore keep failing on that record and stop showing later ones in the partition (inferred, not run).
- Severity from the checking pass: medium.

**Limits:** the app only writes objects, so this needs another client writing to the topic. Found by reading and confirmed by a second reading, not reproduced.

**Risk:** low. Only the handling of bad input changes.

**Direction:** treat parsed values that are not objects the same way as invalid JSON.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: a record holding JSON null: handler throws -> recorded as invalid and skipped past

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A record whose value is null appears as invalid.json and raises the decode error counter
- [ ] #2 Records after the null record in the same partition are still consumed
- [ ] #3 Normal records are shown as before
<!-- AC:END -->
