---
id: RPLAB-43
title: Show every consumed record in the explorer when IDs repeat or are missing
status: To Do
assignee: []
created_date: '2026-12-25T19:01:08Z'
labels:
  - sweep-2026-12
  - slop-audit
  - needs-owner
dependencies: []
references:
  - app/public/app.js:193
  - app/server.js:194
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SLOP AUDIT | Win: medium | Risk: low

The explorer page keeps its list of consumed records in a map keyed only by `record.id`. Two records with the same ID, or two with no ID at all, share one row and replace each other. The page then hides records that were consumed, which is the one thing this page exists to show.

Evidence:
- `app/public/app.js:193-209`: the key is `String(record.id)`, so every record without an ID shares the key `undefined`.
- `app/server.js:194` already sends the partition and offset with each record, and together they are unique in the topic.
- Severity from the checking pass: high.

**Limits:** events made by the app itself carry UUIDs, so this needs records from another client such as `rpk` or the Console. It was found by reading and confirmed by a second reading, not reproduced.

**Risk:** low. Open rows and keyboard focus are kept by the same key, so check that they survive a refresh.

**Direction:** key rows by partition and offset.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: records with a repeated or missing ID: one visible row -> one row per record

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Two records with the same ID on different offsets appear as two rows
- [ ] #2 Two records with no ID appear as two rows
- [ ] #3 An opened row stays open after a refresh that adds other records
<!-- AC:END -->
