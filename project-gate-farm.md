# P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server

Rendered 2026-12-03 09:13 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

Groups the entries filed from the Sketch `remote-gate-farm`: farm-core-connect, farm-tier-run, farm-runner-namespaces, farm-runner-seccomp-env, farm-start-probes, farm-chooser, farm-pair-bootstrap, farm-provisioning, farm-caches-modules, farm-self-update, farm-docs-glossary.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **One script on Septim, and lym on Neve starts the farm over SSH** | [`septim-ssh-shortcut`](design-septim-ssh-shortcut.md) | darn | halted · Code-Bouncer | neve | `A [1]` | 1d<br>16h | farm, gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Farm protocol: reach the farm over a private network, send a delta, and host a budget re-run in its lease**<br>• Neve uses the farm when away from home, over Tailscale rather than an open port | [`farm-over-private-net`](design-farm-over-private-net.md) | darn | T1 |  |  | 23h<br>49m | farm, gate, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) | darn | T9 |  |  | 22h<br>49m | farm, dotnet |
