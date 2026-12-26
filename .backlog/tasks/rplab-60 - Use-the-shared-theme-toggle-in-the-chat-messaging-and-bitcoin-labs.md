---
id: RPLAB-60
title: Use the shared theme toggle in the chat, messaging and bitcoin labs
status: To Do
assignee: []
created_date: '2026-12-25T19:02:04Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - labs/agent-chat/public/app.js:3
  - labs/agent-messaging/public/app.js:3
  - labs/bitcoin/public/app.js:8
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: low | Risk: medium

Three lab pages contain a hand-written light and dark toggle. `labs/common/public/lab-theme.js` already does the same job and takes its storage key from `data-theme-key`.

Confirmed findings by pattern: repeated code 3. A second reading confirmed every location.

Locations:
- `labs/agent-chat/public/app.js:3-18` (16 lines)
- `labs/agent-messaging/public/app.js:3-16` (14 lines)
- `labs/bitcoin/public/app.js:8-20` (13 lines)

**Win:** 43 lines removable in total (estimate from reading, nothing was changed or run).

**Risk:** medium. The saved choice is kept only if the old keys stay: `later-theme`, `relay-theme` and `bitcoin-theme`. The shared script leaves `data-theme` unset when the page follows the system, so page styles and the button label need a look in both themes.

**Direction:** Load the shared script with each page's existing key.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: about 43 lines removed (estimate, confirmed by a second reading)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The three pages load lab-theme.js and contain no toggle code of their own
- [ ] #2 A theme saved before the change is still applied afterward
- [ ] #3 The light, dark and system settings render correctly on all three pages
<!-- AC:END -->
