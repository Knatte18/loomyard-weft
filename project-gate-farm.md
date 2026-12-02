# P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server

Rendered 2026-12-02 18:33 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

Groups the entries filed from the Sketch `remote-gate-farm`: farm-core-connect, farm-tier-run, farm-runner-namespaces, farm-runner-seccomp-env, farm-start-probes, farm-chooser, farm-pair-bootstrap, farm-provisioning, farm-caches-modules, farm-self-update, farm-docs-glossary.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **tmux-tier tests fail in bulk on the farm**<br>• Real-tmux tests lose their servers under the farm runner on Septim; keep tier2 off the farm until fixed | [`farm-tmux-tier-fails`](design-farm-tmux-tier-fails.md) | darn · docs | landing · Finalize | neve | `1` | 29m<br>25m | gate, farm |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A farm run gets SHELL and a UTF-8 locale, so tmux-tier tests pass on the farm**<br>• The farm runner sets SHELL=/bin/sh and LANG=C.UTF-8 for every run | [`farm-run-shell-locale`](design-farm-run-shell-locale.md) | darn · light | T3 |  |  | 13m<br>4m | gate, farm |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Diagnose what the farm tmux fix leaves open**<br>• Whole tmux-tier packages on the farm after the SHELL/locale fix, the unrun tests, the idle binary and lymfarm signal 11 | [`farm-tmux-rest-diagnose`](design-farm-tmux-rest-diagnose.md) | darn · docs | T7 |  |  | 3m<br>3m | gate, farm |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **A farm lease hosts the budget re-run of its own attempt** | [`farm-lease-budget-rerun`](design-farm-lease-budget-rerun.md) |  | 2h<br>2h | gate |
| E11 |  | **One script on Septim, and lym on Neve starts the farm over SSH** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) |  | 1d<br>1h | farm, gate |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Reach the Septim farm from away over a private network such as Tailscale**<br>• Neve uses the farm when away from home, over Tailscale rather than an open port | [`farm-over-private-net`](design-farm-over-private-net.md) |  | 8h<br>8h | farm, docs |
| F8 |  | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) |  | 8h<br>8h | farm, dotnet |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Each gate chooses where it runs: auto, local or farm** | [`gate-host-choice`](design-gate-host-choice.md) |  | 1h<br>48m | gate, farm |
