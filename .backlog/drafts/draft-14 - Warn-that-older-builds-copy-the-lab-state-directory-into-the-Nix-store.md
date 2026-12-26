---
id: DRAFT-14
title: Warn that older builds copy the lab state directory into the Nix store
status: Draft
assignee: []
created_date: '2026-12-26T21:54:15Z'
labels:
  - sweep-2026-12b
  - deploy-safety
  - needs-owner
dependencies: []
references:
  - AGENTS.md:50
  - scripts/local-podman:1
  - .gitignore:13
priority: low
type: docs
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DEPLOY SAFETY | Damage: low | Risk of the fix: low | Disproof pass: narrowed

Lab state lives in `.lab-state` inside the primary checkout. That is safe only because current wrappers give Nix a Git reference, which leaves ignored files out. Wrappers from before November 13 give Nix the whole directory. The directory is empty today and no exposure was seen.

How it gets there:

1. A lab has written state, possibly including Terraform state and saved plans, to `.lab-state` (`scripts/local-podman:7-16`).
2. Someone checks out a commit older than `ece4321` in the primary checkout.
3. They run an old command that evaluates `path:$root`, such as default shell entry or an application image build (`ece4321^:labs/run:5,81`).
4. Nix copies the whole directory, including `.lab-state`, into its store, which all local users can read.

Enforced today: nowhere for older commits. The private mode on the original directory does not protect the copy. `AGENTS.md:50` states that `path:` references copy the directory but does not mention rollback.

Who notices and how it recovers: nobody. The copy stays until it is garbage collected.

Second reader: narrowed the claim. Not every old command makes the copy: commands run inside an existing lab shell and several Terraform inspection commands skip it. A recorded probe in the finished state-move task (RPLAB-37) confirms that `path:` does copy the directory. The Terraform files hold configuration rather than credentials today.

Change: `ece4321`, November 13, 2026, `feat(labs): keep durable lab state in the primary checkout`. Pattern for a CI check: state written inside a source tree that a supported older build passes to Nix with `path:`.

Decision for Karl: this project is archived and kept for reference only. Decide whether this change is worth making at all, or whether to leave the lab as it is.

Smallest change: add one rollback note beside the local state rules: move `.lab-state` out of the checkout before running a commit older than this change.

Damage prevented: Private lab state is not copied during a rollback to a place every local user can read.

Filed as a draft by the reliability sweep of December 26, 2026, after a second agent tried and failed to disprove it. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/reliability.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The local state section tells the reader to move the directory out of the checkout before running an older commit
- [ ] #2 The note names the first commit that is safe
<!-- AC:END -->
