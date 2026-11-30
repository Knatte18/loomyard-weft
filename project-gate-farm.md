# P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server

Rendered 2026-11-30 07:52 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-farm`](design-gate-farm.md) · Age 16h · Owner `neve`

Groups the entries filed from the Sketch `remote-gate-farm`: farm-core-connect, farm-tier-run, farm-runner-namespaces, farm-runner-seccomp-env, farm-start-probes, farm-chooser, farm-pair-bootstrap, farm-provisioning, farm-caches-modules, farm-self-update, farm-docs-glossary.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Farm core: lymfarm, the farmwire protocol, the farm dialling a hub listener, pairing's command and the gaterun move**<br>• `beam: land_notice on` | [`farm-core-connect`](design-farm-core-connect.md)<br>[Sketch](decision-farm-core-connect.md) | jacquard · solid | starting · Worktree-Create | neve | 16h<br>16h | gate, process, cwd, deploy, pattern |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **The farm runner's network, PID and mount namespaces, masks, read-only mounts and uid drop** | [`farm-runner-namespaces`](design-farm-runner-namespaces.md)<br>[Sketch](decision-farm-runner-namespaces.md) | darn · solid | T9 |  | 16h<br>16h | gate |
| T35 | **The expected-finish chooser between the caller's slots and the farm's** | [`farm-chooser`](design-farm-chooser.md)<br>[Sketch](decision-farm-chooser.md) | darn · light | T9 |  | 16h<br>16h | gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **The farm runner's seccomp filter, core-dump limit and redirected environment** | [`farm-runner-seccomp-env`](design-farm-runner-seccomp-env.md)<br>[Sketch](decision-farm-runner-seccomp-env.md) | darn · solid | T19 |  | 16h<br>16h | gate, pattern |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T34 | **The farm server's start probes and lymfarm --probe** | [`farm-start-probes`](design-farm-start-probes.md)<br>[Sketch](decision-farm-start-probes.md) | darn · light | T20 |  | 16h<br>16h | gate |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T36 | **Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings** | [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)<br>[Sketch](decision-farm-pair-bootstrap.md) | darn · light | T34<br>T35 |  | 16h<br>16h | gate |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T37 | **The caller provisions the farm: its Go distribution and the OS packages a tier run needs** | [`farm-provisioning`](design-farm-provisioning.md)<br>[Sketch](decision-farm-provisioning.md) | darn · light | T36 |  | 16h<br>16h | gate |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T38 | **The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs** | [`farm-caches-modules`](design-farm-caches-modules.md)<br>[Sketch](decision-farm-caches-modules.md) | darn · light | T37 |  | 16h<br>16h | gate |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T39 | **The caller brings the farm server up to its own build** | [`farm-self-update`](design-farm-self-update.md)<br>[Sketch](decision-farm-self-update.md) | darn · light | T38 |  | 16h<br>16h | gate |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T40 | **The operator's Septim setup doc, the overview's farm keys and the glossary's farm line** | [`farm-docs-glossary`](design-farm-docs-glossary.md)<br>[Sketch](decision-farm-docs-glossary.md) | darn · docs | T39<br>T35<br>T21 |  | 16h<br>16h | docs, heddle, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **A tier run on the farm: farm lease and queue, the tree into a RAM root, the runner, fallback and the host in records** | [`farm-tier-run`](design-farm-tier-run.md)<br>[Sketch](decision-farm-tier-run.md) | jacquard · solid | T6 |  | 16h<br>16h | gate, git, reconcile |
