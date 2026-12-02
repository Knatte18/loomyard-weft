# P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server

Rendered 2026-12-02 07:36 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

Groups the entries filed from the Sketch `remote-gate-farm`: farm-core-connect, farm-tier-run, farm-runner-namespaces, farm-runner-seccomp-env, farm-start-probes, farm-chooser, farm-pair-bootstrap, farm-provisioning, farm-caches-modules, farm-self-update, farm-docs-glossary.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | landing · Finalize | neve |  | 2d<br>2d | gate |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A loaded farm stays connected, and a farm host runs tiers with its own parallel settings** | [`farm-silence-and-parallel`](design-farm-silence-and-parallel.md) | darn | T39 |  |  | 17h<br>11h | farm, gate |
| T40 | **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39 |  |  | 2d<br>11h | docs, farm, gate, heddle |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Septim farm trial**<br>• The operator-started trial of the gate farm on Septim and what it measures | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1d<br>11h | farm, gate |

## Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B6 |  | **Farm update refusals name a step that does not resend the update**<br>• Some update refusals tell the caller to start the farm again from its shortcut, which does not resend the update | [`farm-update-refusal-wording`](design-farm-update-refusal-wording.md) |  | 10m<br>10m | farm |
| B7 |  | **The farm update record keeps only one refused build**<br>• The farm server records a single refused build, so an earlier refusal is lost when another build is refused | [`farm-update-keeps-one-refusal`](design-farm-update-keeps-one-refusal.md) |  | 10m<br>10m | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E11 |  | **One desktop shortcut on Septim sets up SSH into the farm WSL** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 14h<br>11h | farm, gate |
