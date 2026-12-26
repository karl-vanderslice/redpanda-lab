---
id: DRAFT-19
title: >-
  Let a stopped lab with records move to new ports when another lab holds its
  own
status: Draft
assignee: []
created_date: '2026-12-26T21:54:32Z'
labels:
  - sweep-2026-12b
  - retries-races
  - needs-owner
dependencies: []
references:
  - labs/run:31
  - labs/run:65
  - labs/run:80
  - labs/run:113
  - lab:72
  - labs/sovereignty/lab:62
priority: low
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
RETRIES AND RACES | Damage: low | Risk of the fix: low | Disproof pass: narrowed

Each lab saves a port block and reuses it. The block is tested and released before it is saved, and other labs' saved blocks are not considered, so two labs can hold the same one.

How it gets there:

1. Lab A picks a block, saves it (`labs/run:65-81`) and is later stopped.
2. Lab B probes the same block, finds it free and saves it too. Two labs starting together can also both pass the probe.
3. Lab A starts again and reuses its saved value (`labs/run:31`) while B is running.
4. The port bind fails, and no command gives A a different block without deleting its records (`labs/run:112-119`).

Enforced today: a live port probe and a lock for each lab. Nothing is shared between labs, and `docs/reference/commands.md:94-101` already admits the bind race.

Who notices and how it recovers: the user, when the start fails. Waiting until the other lab stops recovers it with the history intact.

Second reader: narrowed the claim. Neither lab overwrites the other's file, and no deletion is forced: the saved block works again once it is free. What remains is that both labs cannot run together without `down` on one of them. The estimated chance is about 9 in 16,000 for a pair of labs.

Outline of the failing test: force two labs to the same first port choice and start both. Assert that the saved blocks differ and both labs start. The second container start should fail today. This was not run with containers.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: take one shared lock while choosing ports, reserve each block with an exclusive file that `down` releases, and allow a stopped lab to move to a new block.

Damage prevented: Running two labs at once no longer requires deleting one lab's records to clear a port clash.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The forced-collision test passes: two labs with the same first choice save different blocks and both start
- [ ] #2 A stopped lab with records can start again on new ports after its old ones are taken
- [ ] #3 `down` releases the reservation
<!-- AC:END -->
