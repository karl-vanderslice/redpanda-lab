---
id: DRAFT-1
title: >-
  Stop the telemetry upgrade when the backup fails, and keep the backup across
  reboots
status: Draft
assignee: []
created_date: '2026-12-26T21:53:58Z'
labels:
  - sweep-2026-12b
  - silent-failures
  - needs-owner
dependencies: []
references:
  - docs/how-to/failure-and-recovery.md:47
  - docs/how-to/failure-and-recovery.md:51
  - docs/how-to/failure-and-recovery.md:54
  - README.md:31
  - >-
    /home/karl/Projects/src/git.vslice.haus/karl/nix-config/hosts/darth-vader/users/karl/default.nix:181
  - >-
    /home/karl/Projects/src/git.vslice.haus/karl/nix-config/modules/nixos/storage/reboot-ephemeral-directories/scripts.nix:35
  - >-
    /home/karl/Projects/src/git.vslice.haus/karl/nix-config/modules/nixos/storage/reboot-ephemeral-directories/scripts.nix:57
priority: medium
type: bug
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SILENT FAILURES | Damage: medium | Risk of the fix: low | Disproof pass: survives

The upgrade guide is meant to take a private backup of the telemetry volumes before `just up` starts a newer Grafana, whose database migration cannot be undone by the older image. In fact the steps carry on after a failed export, and a good backup is saved in a directory this workstation clears at boot. No lab is running and no backup directory exists today.

How it gets there:

1. The reader pastes the block at `docs/how-to/failure-and-recovery.md:45-54`, linked from `README.md:31`.
2. A volume export fails. The block has no `set -e`, no `&&` and no archive check, so it continues.
3. Line 53 prints "Private backup:" and line 54 runs `just up`, which can migrate the database.
4. Separately, a backup that did work sits under `~/.cache`. The host sets `rotateOnBoot = true` for that directory (`nix-config/hosts/darth-vader/users/karl/default.nix:181`), so it is renamed at boot and later deleted. The live volumes survive.

Enforced today: nowhere. No script or wrapper performs or checks the backup.

Who notices and how it recovers: Podman prints its own error in the middle of the output, followed by a backup path and a normal startup. The reboot loss prints nothing. If a rollback is needed after either case, there is nothing to restore.

Second reader: looked for a wrapper or validation step and found none. Running the block with a stub export that exits 125 printed the path, started the upgrade, exited 0 and left no files.

What fires today: nothing beyond Podman's own error line. The one alert that would catch it is a failed `tar -tf` check on either archive before the upgrade starts.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: run the block in a `set -euo pipefail` subshell that lists both archives with `tar -tf` before `just up`, and save under `${XDG_STATE_HOME:-$HOME/.local/state}/redpanda-lab` with the private directory mode kept.

Damage prevented: Saved dashboards, annotations and metric history are not lost in an upgrade that looked backed up.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 With an export that fails, the block exits nonzero and `just up` does not run
- [ ] #2 An empty or unreadable archive stops the upgrade
- [ ] #3 The backup path is outside `~/.cache` and its directory is readable only by its owner
<!-- AC:END -->
