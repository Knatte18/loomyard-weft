# P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server

Rendered 2026-12-01 18:51 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-farm`](design-gate-farm.md) · Age 2d · Owner `neve`

Groups the entries filed from the Sketch `remote-gate-farm`: farm-core-connect, farm-tier-run, farm-runner-namespaces, farm-runner-seccomp-env, farm-start-probes, farm-chooser, farm-pair-bootstrap, farm-provisioning, farm-caches-modules, farm-self-update, farm-docs-glossary.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T37 | **The caller provisions the farm: its Go distribution and the OS packages a tier run needs** | [`farm-provisioning`](design-farm-provisioning.md)<br>[Sketch](decision-farm-provisioning.md) | darn · light | landing · Finalize | neve | 2d<br>2d | gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T38 | **The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs** | [`farm-caches-modules`](design-farm-caches-modules.md)<br>[Sketch](decision-farm-caches-modules.md) | darn · light | T37 |  | 2d<br>2d | gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | T38 |  | 2d<br>2d | gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T40 | **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39 |  | 2d<br>2d | docs, heddle, gate |

## Enhancements (2)

| # | Prio | Note | Slug | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E11 |  | **One desktop shortcut on Septim sets up SSH into the farm WSL** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 1h<br>31m | gate |
| E13 |  | **Farm host runs tiers with its own -p and GOMAXPROCS**<br>• A farm host takes parallel settings sized to its own threads, not the hub machine tier values; measure Septim again. | [`farm-own-parallel-settings`](design-farm-own-parallel-settings.md) | T37 | 19m<br>19m | gate |
