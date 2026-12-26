---
id: RPLAB-62
title: Stop compiling Terraform from source on every GitHub Actions run
status: To Do
assignee: []
created_date: '2026-12-25T19:02:12Z'
labels:
  - sweep-2026-12
  - ci-win
  - needs-owner
dependencies: []
references:
  - labs/terraform/default.nix:3
  - .github/workflows/pages.yml:3
  - .github/workflows/pages.yml:28
  - scripts/check:31
  - labs/terraform/lab:162
  - docs/labs/terraform.md:134
  - flake.nix:94
priority: low
type: chore
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CI Win | Win: low | Risk: medium

Every run of the Checks and Pages workflow compiles Terraform 1.16.4 and its Go modules from source, because the runner has no Nix cache and no ready-made package was used. Only the Terraform lab check needs it. The workflow also has no path filter, so pushes that touch only backlog files pay the full price. The CI audit and the cost audit found this separately.

Evidence:
- `.github/workflows/pages.yml:28` runs `scripts/check`, which at line 31 calls the Terraform lab check, which builds the image from `labs/terraform/default.nix:3`.
- All 28 successful runs compiled Terraform: mean 335 s, range 242 to 397 s, 2.61 hours in total (measured from run logs).
- Latest run, 48628527581 on 12/10: 486 s in total, 435 s in the check step, 328 s of that on Terraform.
- 5 of 30 runs were for pushes touching only backlog or note files, 2,118 s in total, all in October.
- HashiCorp's ready-made 1.16.4 archive for 64-bit Intel Linux exists and is 36 MB.

**Win:** about 3x faster runs (estimate). The project now gets about one run a month, so a checking pass put the saving at no more than 5.4 minutes per active month, less download and packaging time. No money is saved: standard runners are free for a public repository.

**Risk:** medium, raised by the checking pass. The swap also changes the local tool and the lab image, not only CI. That image is given the user's Podman socket, and changing it invalidates reviewed plans (`labs/terraform/lab:162-171`, `243-244`). ARM64 needs its own archive and hash. Checking both architectures and the origin of the binary first would reduce the risk. `docs/labs/terraform.md:134` describes the current origin.

**Direction:** package the pinned vendor binary, or turn the workflow off.

**Decision for Karl:** the project is archived. He can accept the vendor binary, disable the workflow (which also stops the checks and the Pages publication), or leave it as it is.

Win: 486 s -> about 160 s per run (estimate, about 3x); at most 5.4 minutes saved per active month

Filed as a draft by the discovery sweep of December 25, 2026. Nothing was changed. Full evidence: /home/karl/Projects/.cache/sweep-2026-12-25/site/index.html
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A full gate run logs no Terraform source or Go module build
- [ ] #2 The check step finishes in under 180 s on a standard runner
- [ ] #3 The Terraform lab check passes and reports 1.16.4 on both supported Linux systems
- [ ] #4 docs/labs/terraform.md describes the origin of the binary
- [ ] #5 A push touching only .backlog files starts no workflow run
<!-- AC:END -->
