# P1 Approved lym machines run each other's gate tier runs

Rendered 2026-12-19 10:47 UTC; every age below is as of then.
Under: [Board](README.md).

[`peer-machines`](design-peer-machines.md) · Age 3d · Owner `neve`

Groups the entries filed from the Sketch `lym-peer-mesh`: peer-link-core, peer-own-user-runner, peer-ssh-entry-link, peer-placement-keep-off, peer-watch-release-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Farm start probe asks a native Linux machine for WSL settings**<br>• farmserve.ProbeMachine runs the swap and interop probes with WSL ways forward on every machine, so lym peer start on native Linux fails its own-user farm server | [`farm-probe-wsl-only-on-wsl`](design-farm-probe-wsl-only-on-wsl.md) | darn | landing · Finalize | neve | `A [1]` | 36m<br>36m | farm |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Record Septim's kernel release from the real machine** | [`farm-probe-wsl-o-followup-c9700c`](design-farm-probe-wsl-o-followup-c9700c.md) | darn | T17 |  |  | 10m<br>0m | farm |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | `draft` **lym peer approve always asks for hubs and slots, and shows the pairing code**<br>• An approve with no --hubs or --slots asks for them, or refuses, instead of approving a peer for no hub at a default of 1 or 2 slots; every approve shows the pairing code; add lym version | [`peer-approve-hubs-slots`](design-peer-approve-hubs-slots.md) | darn | T17 |  |  | 4m<br>4m | farm |
