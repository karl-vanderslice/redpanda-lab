---
id: RPLAB-35
title: Define Redpanda Lab learning outcomes and project boundaries with Karl
status: To Do
assignee:
  - '@karl'
created_date: '2026-10-19T16:28:00Z'
updated_date: '2026-12-26T14:53:50Z'
labels: []
dependencies: []
references:
  - EZRA-26
documentation:
  - >-
    .backlog/docs/doc-1 -
    Redpanda-Lab-first-pass-portfolio-interview-2026-10-19.md
ordinal: 35000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Karl confirmed the Lab role, both personal and learner audiences, and end-to-end broker/application emphasis in the linked first-pass record. These broad answers leave the deeper learning and interface definition open. Karl owns that definition; the coordinator must not invent a feature queue or replace existing lab, architecture, blueprint, or task owners. This task is later planning work, not authority to implement, start labs, access Podman sockets, publish services, or complete existing RPLAB-13/RPLAB-27 work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Karl confirms concrete learning outcomes for both his experiments and other learners, connecting broker behavior with working application decisions, failure, and recovery.
- [ ] #2 The definition identifies which existing labs, guides, architecture, and blueprints support those outcomes, and records explicit scope and non-goals without selecting unrequested features or treating blueprints as deployed systems.
- [ ] #3 Applicable supported Ezra interfaces and a working ezraOS .exe app requirement are recorded with the existing owners, including a meaningful UI for API-only work, without claiming delivery, activation, or an end-user Ezra assistant.
- [ ] #4 Karl confirms the next bounded scope and its observable verification criteria, with runtime, destructive operations, publication, and required check effects distinguished from planning authority.
<!-- AC:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: discovery sweep triage
created: 2026-12-26T14:53:50Z

---

Closing: the lab is archived and kept for reference only, so there are no new learning outcomes or scope to define. This was an automated triage pass; it will be reopened if wrong. Evidence: Karl's 2026-11-13 answers (ledger 1d3a1ac6) made the lab reference-only, the registry lists it as archived, and Ezra's profile calls this task moot. Karl approved this closure batch on December 26, 2026.

---
<!-- COMMENTS:END -->
