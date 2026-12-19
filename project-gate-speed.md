# P2 Make the gates fast again

Rendered 2026-12-19 14:26 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Serve the production git reads of the fabric engine and loomcli through the in-process go-git reader** | [`git-reads-in-process`](design-git-reads-in-process.md) | darn | Code-Burler-Fix | neve | `A [1]` | 40m<br>40m | git, gate, testkit |
| T4 | **Cut the git processes of loomcli, pairteardown and beamcli in production code and tests** | [`loomcli-pair-beam-git-cut`](design-loomcli-pair-beam-git-cut.md) | darn | landing · Finalize | neve | `A [1]` | 40m<br>40m | git, gate, testkit |
| T7 | **Judge a branch that predates a baseline cut against its own base, or merge the parent first** | [`baseline-stale-branch`](design-baseline-stale-branch.md) | darn | halted · Code-Bouncer | neve | `B [2]` | 31m<br>31m | gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Share git reads across one landing Finalize in landingshed and the fabric engine** | [`finalize-read-sharing`](design-finalize-read-sharing.md) | darn | T3 |  |  | 21m<br>20m | git, gate, landing |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Cut the git processes of a pair add in the fabric engine and the hub builder** | [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md) | darn | T3<br>T2 |  |  | 20m<br>20m | git, gate, testkit |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Driver liveness record for the whole life of an llm driver session** | [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md) | darn · solid | T18<br>T6<br>T12<br>T15 |  |  | 1h<br>3m | dobby, batten |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>19h | dobby, batten |
