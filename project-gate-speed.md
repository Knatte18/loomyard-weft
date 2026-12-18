# P2 Make the gates fast again

Rendered 2026-12-18 09:20 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 1d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The dobby spawns no pass for a run with nothing to do**<br>• Every 30 s the dobby spawns a batten run and two batten step processes per run, about two cores on Neve | [`dobby-pass-wave-cpu`](design-dobby-pass-wave-cpu.md) | darn · solid | landing · Finalize | neve | `A [1]` | 1h<br>1h | dobby, batten |
| T35 | **Cut the import closure every test pulls in through tmuxkit**<br>• 273 of 274 test packages import tmuxkit, so a change to lymdirs, fsx or logger runs the whole tree. | [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md) | darn · solid | landing · Finalize | neve | `B [2]` | 18h<br>18h | testkit, gate |
| T38 | **Read remote URLs and repository config in process**<br>• git config --list and remote get-url are 20 percent of the heavy test packages git processes, and run in production too. | [`git-lookups-in-process`](design-git-lookups-in-process.md) | darn | landing · Finalize | neve | `B [2]` | 17h<br>17h | git, gate |
| T39 | **Count I/O, page faults and context switches per test package**<br>• CPU time rises with load; add kernel child counts that hold across machines and loads to costkit. | [`costkit-kernel-counts`](design-costkit-kernel-counts.md) | darn | landing · Finalize | neve | `A [1]` | 17h<br>17h | testkit, gate |
| T49 | **Report the local rerun of farm-skipped tests apart from the farm record** | [`farm-skipped-tes-followup-03762e`](design-farm-skipped-tes-followup-03762e.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>2h | gate, farm |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T37 | **Build pairs into hubforge templates once per test binary**<br>• Fixture git is 52 percent of seven git-heavy packages, most of it a pair built per test; build pairs into shared templates. | [`hubforge-pair-templates`](design-hubforge-pair-templates.md)<br>[Sketch](decision-hubforge-pair-templates.md) | raddle |  | 4 |  | 17h<br>1h | testkit, fabric, gate |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Restructure the battencli and fabriccli tests after the hub templates** | [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md) | darn · solid | T37 |  |  | 2h<br>2h | batten, fabric, testkit |
| T28 | **loomcli tests on shared hub templates; queue, parent push, reads and wiring rules into loomcore** | [`loomcli-core-landing-wiring`](design-loomcli-core-landing-wiring.md)<br>[Sketch](decision-loomcli-core-landing-wiring.md) | darn · light | T10 |  |  | 2h<br>2h | loom, landing |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T15<br>T30 |  |  | 22h<br>22h | testkit, gate |
| T48 | **loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core** | [`loomcli-core-records-await`](design-loomcli-core-records-await.md)<br>[Sketch](decision-loomcli-core-records-await.md) | darn · light | T28<br>T10 |  |  | 2h<br>2h | loom, pattern |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Finalize runs the whole landing gate again on a head it already passed** | [`finalize-gate-reruns-same-head`](design-finalize-gate-reruns-same-head.md) |  | 0m<br>0m | landing, gate |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 22m<br>22m | dobby, batten |
| E4 |  | **Skip probe passes for llm-driven running and spent-halted children** | [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md) |  | 22m<br>22m | dobby, batten |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide Neve fallback -p after the tier2 parallelism bench** | [`neve-gate-paral-150fed-decisions`](design-neve-gate-paral-150fed-decisions.md) |  | 1h<br>1h |  |
