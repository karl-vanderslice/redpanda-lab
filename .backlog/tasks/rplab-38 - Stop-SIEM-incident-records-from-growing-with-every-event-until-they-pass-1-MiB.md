---
id: RPLAB-38
title: Stop SIEM incident records from growing with every event until they pass 1 MiB
status: To Do
assignee: []
created_date: '2026-12-25T19:00:52Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/siem/model.mjs:67
  - labs/siem/model.mjs:96
  - labs/siem/public/app.js:194
priority: high
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: high | Risk: low

Every event that joins an incident copies the whole evidence list, plus every earlier transition with its own ID list, into the log record, the receipt and /api/state. A brute-force burst, the thing this lab detects, produces 437 MB of state from 300 failed logins, and the 210th record passes 1 MiB. Redpanda's documented default batch limit is 1 MiB, so the append would be refused and writes would stop (inferred, no broker was run).

Evidence:
- 300 failed logins in one minute, original: 1,680 ms CPU, 217.53 MB log, 2,117.9 KB largest record, 437.22 MB state (node eq.mjs, real model code, synthetic data)
- same 300, prototype: 34 ms, 0.18 MB, 0.7 KB, 0.31 MB; 1,000 events: 190 ms, 0.61 MB log, 1.02 MB state
- 7,200 random commands, 1,683 of them analyst actions: receipts and incidents equal; old-format logs replayed by the new code: equal
- the repository's unmodified labs/siem/e2e.sh passes on the prototype, with a file-backed stand-in for the broker
- a 60-record log written by the original server loads in the new one
- labs/siem/model.mjs:79 copies previous transitions and all evidence IDs

**Win:** 300-event burst: 437.22 -> 0.31 MB state, 217.53 -> 0.18 MB log, 1,680 -> 34 ms CPU (measured prototype).

**Risk:** low. Old logs still replay, receipts keep their shape and the e2e script passes. Left over: transitions show a count instead of IDs (page updated in the prototype), and old code cannot read new records, so a rollback needs a reset of this disposable lab.

**Direction:** Log a schema 2 record holding only the change (new evidence, status, severity, one transition) and keep the old reducer for schema 1 records. Rebuild full receipts when they are read, and send evidence counts instead of ID lists per transition in the incident views.

The size growth was measured. The refused append is an inference from the default 1 MiB batch limit and still needs a run against the real broker.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: 300-event burst: 437.22 -> 0.31 MB state, 217.53 -> 0.18 MB log, 1,680 -> 34 ms CPU (measured prototype)

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 1,000 same-incident events keep every log record under 10 KB
- [ ] #2 /api/state after 300 same-incident events is under 2 MB
- [ ] #3 Incident evidence, status and revision match the old reducer on a random command stream
<!-- AC:END -->
