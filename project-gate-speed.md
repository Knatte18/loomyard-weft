# P2 Make the gates fast again

Rendered 2026-12-19 15:04 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Serve the production git reads of the fabric engine and loomcli through the in-process go-git reader** | [`git-reads-in-process`](design-git-reads-in-process.md) | darn | landing · Finalize | neve | `A [1]` | 1h<br>1h | git, gate, testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Share git reads across one landing Finalize in landingshed and the fabric engine** | [`finalize-read-sharing`](design-finalize-read-sharing.md) | darn | T3 |  |  | 59m<br>59m | git, gate, landing |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the git processes of a pair add in the fabric engine and the hub builder** | [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md) | darn | T3<br>T2 |  |  | 59m<br>59m | git, gate, testkit |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | `draft` **Cut fixture-setup and transport git in the fabricengine test rig** | [`git-reads-in-pro-followup-da5076`](design-git-reads-in-pro-followup-da5076.md) | darn · solid |  |  |  | 2m<br>1m | fabric, git, gate, testkit |
