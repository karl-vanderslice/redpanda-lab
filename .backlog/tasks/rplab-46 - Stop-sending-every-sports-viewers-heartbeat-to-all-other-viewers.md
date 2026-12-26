---
id: RPLAB-46
title: Stop sending every sports viewer's heartbeat to all other viewers
status: To Do
assignee: []
created_date: '2026-12-25T19:01:18Z'
labels:
  - sweep-2026-12
  - 10wh
  - needs-owner
dependencies: []
references:
  - labs/sports/server.mjs:67
  - labs/sports/server.mjs:122
  - labs/sports/server.mjs:214
  - labs/sports/public/app.js:232
priority: medium
type: enhancement
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
10WH | Win: medium | Risk: low

Each playing viewer sends a heartbeat every 10 seconds, and the server answers each one by sending a full 12 KB snapshot to every connected viewer. Traffic grows with the square of the audience, up to the limit of 100 viewers. A 10-second pulse already refreshes everyone, so other viewers do not need a frame per heartbeat.

Evidence:
- 100 viewers playing for 20 s, real server and live streams: 12.212 -> 0.243 MB/s, 1,009.9 -> 20.0 frames/s, 9.95% -> 2.50% CPU (node sp.mjs 100)
- 10 viewers: 0.129 -> 0.024 MB/s, 11.0 -> 2.0 frames/s
- the unmodified labs/sports/e2e.sh passes on both versions, with synthetic video clips and a file-backed stand-in for the broker
- labs/sports/server.mjs:67 notify(), :122 calls it for every event, :214 is the 10 s pulse

**Win:** 100 viewers: 12.212 -> 0.243 MB/s and 1,009.9 -> 20.0 frames/s (50x, measured prototype); 10 viewers: 5.4x.

**Risk:** low. Other viewers see playback counts and playback feed lines up to 10 seconds late. Scores stay immediate. The change is two lines.

**Direction:** For play, pause and heartbeat events, send the new snapshot only to the viewer who caused it. Scores, follows and watchlist changes still go to everyone at once.

**Decision for Karl:** this project is archived and kept for reference only (his 11/13 answer, as recorded by the backlog triage). Decide whether this change is worth making at all, or whether to leave the lab as it is.

Win: 100 viewers: 12.212 -> 0.243 MB/s and 1,009.9 -> 20.0 frames/s (50x, measured prototype); 10 viewers: 5.4x

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 100 playing viewers cause under 0.5 MB/s of live-feed traffic
- [ ] #2 A score reaches every connected viewer without waiting for the pulse
- [ ] #3 labs/sports/e2e.sh passes unchanged
<!-- AC:END -->
