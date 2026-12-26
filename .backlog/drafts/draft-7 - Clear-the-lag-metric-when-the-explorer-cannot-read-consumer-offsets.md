---
id: DRAFT-7
title: Clear the lag metric when the explorer cannot read consumer offsets
status: Draft
assignee: []
created_date: '2026-12-26T21:54:06Z'
labels:
  - sweep-2026-12b
  - silent-failures
  - needs-owner
dependencies: []
references:
  - app/server.js:69
  - app/server.js:163
  - app/server.js:164
  - telemetry/grafana/dashboards/redpanda-lab.json:263
  - telemetry/grafana/dashboards/redpanda-lab.json:275
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SILENT FAILURES | Damage: medium | Risk of the fix: low | Disproof pass: survives

The dashboard promises that "No data means lag could not be measured" (`telemetry/grafana/dashboards/redpanda-lab.json:263`). In fact a failed offset read leaves the last number in place, often a green 0.

How it gets there:

1. An offset read succeeds and sets the gauge (`app/server.js:163`).
2. A later read fails or times out.
3. The catch at `app/server.js:164-167` sets the page's lag to null and records the message, but does not touch the gauge, count an error or log.
4. Prometheus keeps scraping the old value and Grafana draws it as current.

Enforced today: nowhere for the metric. The explorer page does show "Unavailable", so only Prometheus and Grafana are wrong.

Who notices and how it recovers: nobody watching the dashboards. The next successful read corrects the number, but the recorded history for the gap stays wrong.

Second reader: looked for a reset of the gauge or a Prometheus rule for failed reads and found neither. Running the real function with a stub client gave lag 0 and gauge 0 when healthy, then lag null and gauge still 0 when failing. It was not run against live brokers.

What fires today: a notice on the explorer page only. The one alert that would catch it: `increase(lab_errors_total{operation="lag"}[1m]) > 0` for 30 seconds in `telemetry/alerts.yml`.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: in the catch, set the gauge to NaN and increment `lab_errors_total` with operation `lag`. If the panel does not show NaN as missing, remove the series instead.

Damage prevented: The dashboard stops showing a healthy backlog number while nobody can measure it.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 After a failed offset read, `/metrics` no longer reports the previous lag
- [ ] #2 `lab_errors_total{operation="lag"}` increases on each failed read
- [ ] #3 The next good read restores the gauge
<!-- AC:END -->
