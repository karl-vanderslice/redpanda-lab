---
id: DRAFT-8
title: Alert when the explorer consumer stalls or its app is down
status: Draft
assignee: []
created_date: '2026-12-26T21:54:07Z'
labels:
  - sweep-2026-12b
  - silent-failures
  - needs-owner
dependencies: []
references:
  - telemetry/alerts.yml:15
  - telemetry/alerts.yml:16
  - app/server.js:206
  - app/public/app.js:275
  - telemetry/grafana/dashboards/redpanda-lab.json:1181
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SILENT FAILURES | Damage: medium | Risk of the fix: low | Disproof pass: survives

The dashboards and alerts should show when events stop being handled. The only lag alert requires the consumer to be paused on purpose, no rule covers a dead app, and the error panel says "No errors recorded" when a dead app sends no data.

How it gets there:

1. One partition gets stuck. A record whose JSON value is null does this today: it parses, then reading its creation time throws, and the client seeks back to the same record.
2. The page still says "Consuming", because that label follows only the pause flag (`app/public/app.js:275-277`). `ready` was set once at startup and nothing in the consume path clears it (`app/server.js:206`).
3. The lag rule does not match, because it requires `lab_consumer_paused == 1` (`telemetry/alerts.yml:15-18`). The other two rules watch brokers.
4. If the app itself stops, no rule matches either, and once its data ages out the error panel shows its text for missing data, "No errors recorded" (`telemetry/grafana/dashboards/redpanda-lab.json:1181`).

Enforced today: nowhere.

Who notices and how it recovers: only someone who sees lag not falling, reads the container log, or checks the separate "App metrics reachable" panel. Recovery is manual.

Second reader: checked every alert rule, the status label and the panel description, and found nothing that covers a stalled unpaused consumer or warns about a dead app. The throw on null was confirmed in scratch. The full stall was not run because it needs live brokers.

What fires today: nothing. The one alert that would catch it is the rule described below. No Alertmanager is configured, by documented choice, so it would show in Prometheus. The null-record task (RPLAB-49) removes one trigger, not the missing alert.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: add a rule for growing lag while `lab_consumer_paused == 0`, held for two minutes, combined with `up{job="lab-app"} == 0`, and change the panel text to "No error data" with a pointer to "App metrics reachable".

Damage prevented: Someone can see that events stopped being handled, instead of a "Consuming" label and "No errors recorded".

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 With an unpaused consumer stuck and new events arriving, the rule becomes firing
- [ ] #2 Stopping the app makes the rule fire
- [ ] #3 A normal generator run does not fire it
- [ ] #4 With the app stopped past the query window, the error panel does not claim there were no errors
<!-- AC:END -->
