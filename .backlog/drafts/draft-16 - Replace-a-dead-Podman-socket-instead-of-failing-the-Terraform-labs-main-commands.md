---
id: DRAFT-16
title: >-
  Replace a dead Podman socket instead of failing the Terraform lab's main
  commands
status: Draft
assignee: []
created_date: '2026-12-26T21:54:22Z'
labels:
  - sweep-2026-12b
  - half-finished
  - needs-owner
dependencies: []
references:
  - labs/terraform/lab:131
  - labs/terraform/lab:132
  - labs/terraform/lab:134
  - labs/terraform/lab:145
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
HALF-FINISHED WORK | Damage: low | Risk of the fix: low | Disproof pass: narrowed

The Terraform wrapper starts a private Podman service and removes its socket when it exits. A hard kill skips that cleanup, and the next run treats the leftover socket file as a working service.

How it gets there:

1. A command starts the service and registers the exit handler (`labs/terraform/lab:131-134`).
2. The wrapper and the service are both killed outright, so the socket file remains with no listener.
3. The next command sees a socket file and skips starting a service (`labs/terraform/lab:132`).
4. The connection fails (`labs/terraform/lab:145`). This run owns no service, so its exit handler does not remove the file either, and every retry fails the same way.

Enforced today: nowhere. The wrapper tests only that the socket file exists.

Who notices and how it recovers: the user, through a connection error. Deleting the file fixes it, and so does a reboot or full logout.

Second reader: narrowed the claim. Plan, apply, up, down, show, check and the tests that call them are blocked. Status, urls, rpk, health and drift exit earlier and still work. If only the wrapper is killed, the service may remain usable. The socket test was reproduced with a synthetic socket, not with the wrapper itself.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: test the wrapper's own default socket with a short request while holding the lifecycle lock, and if it does not answer, remove it and start a new service. Never remove an explicitly supplied socket.

Damage prevented: One hard kill does not block planning, applying or destroying the lab until a hidden file is deleted.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 With a dead default socket file in place, plan starts a new service and continues
- [ ] #2 An explicitly supplied dead socket still fails with a clear message and is not removed
- [ ] #3 A live default socket is reused
<!-- AC:END -->
