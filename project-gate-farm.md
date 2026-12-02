# P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server

Rendered 2026-12-02 20:32 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

Groups the entries filed from the Sketch `remote-gate-farm`: farm-core-connect, farm-tier-run, farm-runner-namespaces, farm-runner-seccomp-env, farm-start-probes, farm-chooser, farm-pair-bootstrap, farm-provisioning, farm-caches-modules, farm-self-update, farm-docs-glossary.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Tier2 passes whole on the farm**<br>• SHELL=/bin/bash on farm runs, tests needing a Claude account or nesting a runner stay local, no warning in parsed JSON | [`farm-tier2-green`](design-farm-tier2-green.md) | darn · light | landing · Finalize | neve | `A` | 1h<br>21m | farm, gate, reed, loom |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **battencli tests seed their own account registry** | [`battencli-account-hermetic`](design-battencli-account-hermetic.md) | `A` | 15m<br>15m | batten |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **A farm lease hosts the budget re-run of its own attempt** | [`farm-lease-budget-rerun`](design-farm-lease-budget-rerun.md) | `A` | 4h<br>4h | gate |
| E11 |  | **One script on Septim, and lym on Neve starts the farm over SSH** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) | `A` | 1d<br>3h | farm, gate |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Reach the Septim farm from away over a private network such as Tailscale**<br>• Neve uses the farm when away from home, over Tailscale rather than an open port | [`farm-over-private-net`](design-farm-over-private-net.md) | `A` | 10h<br>10h | farm, docs |
| F8 |  | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) | `A` | 10h<br>10h | farm, dotnet |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **A gate tier can stay off the farm** | [`gate-tier-local-only`](design-gate-tier-local-only.md) |  | 27m<br>21m | gate |
