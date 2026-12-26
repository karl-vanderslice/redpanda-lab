---
id: DRAFT-10
title: Prevent an older docs build from replacing a newer one on the site
status: Draft
assignee: []
created_date: '2026-12-26T21:54:09Z'
labels:
  - sweep-2026-12b
  - retries-races
  - needs-owner
dependencies: []
references:
  - .github/workflows/pages.yml:4
  - .github/workflows/pages.yml:41
  - .github/workflows/pages.yml:50
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
RETRIES AND RACES | Damage: medium | Risk of the fix: low | Disproof pass: survives

The site should show the newest successful push to master. Each push runs its own checks and only the deploy step is queued, so whichever run finishes last wins, even when its commit is older.

How it gets there:

1. Two pushes to master start two runs, each building its own docs (`.github/workflows/pages.yml:13-39`).
2. The newer run finishes its checks first and deploys.
3. The older run finishes later and joins the deploy group, which is now empty (`.github/workflows/pages.yml:50-52`).
4. The deploy job checks the branch name but not whether its commit is still the head of master (`.github/workflows/pages.yml:41-44`), so it publishes the older docs.

Enforced today: the workflow's concurrency group prevents deploys at the same moment. Nothing orders them by commit.

Who notices and how it recovers: nobody, unless someone spots old text on the site. The next push or a rerun of the newest deploy repairs it.

Second reader: checked triggers, artifact identity and queue scope and found no freshness check. Saved run history shows 3 overlaps in 34 master runs and no reversal, so this is reachable but has not been seen. Remote environment rules were not checked.

Outline of the failing test: make two master commits with different docs text, delay the first run's checks, push both, and assert the site shows the second commit. By the workflow rules it shows the first today. This was not run.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: move the concurrency group to the whole workflow for master with older runs cancelled, and have the deploy job stop when its commit is no longer the head of master.

Damage prevented: The public docs do not go back to an older version and stay there until the next push.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The delayed-older-run test passes: with the first of two pushes delayed in its checks, the site shows the second commit
- [ ] #2 Rerunning an old workflow does not publish its docs
- [ ] #3 A single push still deploys
<!-- AC:END -->
