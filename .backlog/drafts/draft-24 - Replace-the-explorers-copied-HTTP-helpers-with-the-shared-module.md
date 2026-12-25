---
id: DRAFT-24
title: Replace the explorer's copied HTTP helpers with the shared module
status: Draft
assignee: []
created_date: '2026-12-25T19:02:08Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - app/server.js:226
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: low | Risk: medium

The explorer server carries its own error class, JSON body reader, loopback checks, write guard and static file handler (also lines 324-337). They duplicate `labs/common/http.mjs:1-69`. Part of this code is the guard against requests from other sites, so a fix made only in the shared copy would miss the explorer.

Confirmed findings by pattern: repeated code 1. A second reading confirmed every location.

Locations:
- `app/server.js:226-270` (40 lines)

**Win:** 40 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** medium. `app/Containerfile` copies only files from `app/`, so the shared module has to be added to the image. The explorer keeps a 64 KiB body limit and lets the host `app:3000` read `/metrics`; both must survive.

**Direction:** Import the shared module and pass the two differences in.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 40 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 app/server.js defines no copies of the shared HTTP helpers
- [ ] #2 tests/http-routes.mjs passes, including the foreign Host checks
- [ ] #3 The 64 KiB body limit and the /metrics access for app:3000 are unchanged
<!-- AC:END -->
