# P2 Make the gates fast again

Rendered 2026-12-17 15:21 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 6h · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Cut internal/gatecli test cost in git calls, processes and sleep** | [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md) | darn · light | Darn-Write | neve | `B [2]` | 5h<br>1h | testkit, gate |

## Ready (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Cut the git calls of loomcli tests through a pure loom core and in-process reads**<br>• Restructure internal/loomcli the way fabricengine was cut: rules into loomcore, reads in process, broad flow tests | [`loomcli-test-restructure`](design-loomcli-test-restructure.md)<br>[Sketch](decision-loomcli-test-restructure.md) | raddle |  | 4 |  | 2h<br>1h | loom, testkit, gate |
| T9 | **Run locally the tests a farm finalize call skipped**<br>• A finalize call on a farm peer leaves out the Landlock, subuid and toolchain tests; the landing runs them on the local machine. | [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md) | darn |  | 6 |  | 9m<br>9m | gate, farm |
| T33 | **Measure gate parallelism on Neve at -p 4, 6 and 8**<br>• Research: does a higher -p and GOMAXPROCS shorten a whole-tree tier2 call on Neve without slowing the agents. | [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md) | darn · research |  | 7 |  | 9m<br>9m | gate |
| T35 | **Cut the import closure every test pulls in through tmuxkit**<br>• 273 of 274 test packages import tmuxkit, so a change to lymdirs, fsx or logger runs the whole tree. | [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md) | darn · solid |  | 8 |  | 8m<br>8m | testkit, gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T15<br>T30<br>T32 |  |  | 4h<br>4h | testkit, gate |

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T37 | `draft` **Build pairs into hubforge templates once per test binary**<br>• Fixture git is 52 percent of seven git-heavy packages, most of it a pair built per test; build pairs into shared templates. | [`hubforge-pair-templates`](design-hubforge-pair-templates.md) | motif |  |  |  | 0m<br>0m | testkit, fabric, gate |
| T38 | `draft` **Read remote URLs and repository config in process**<br>• git config --list and remote get-url are 20 percent of the heavy test packages git processes, and run in production too. | [`git-lookups-in-process`](design-git-lookups-in-process.md) | darn |  |  |  | 0m<br>0m | git, gate |
| T39 | `draft` **Count I/O, page faults and context switches per test package**<br>• CPU time rises with load; add kernel child counts that hold across machines and loads to costkit. | [`costkit-kernel-counts`](design-costkit-kernel-counts.md) | darn |  |  |  | 0m<br>0m | testkit, gate |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Decide on the fixture and git-layer findings of the git call sources study**<br>• Pairs built per test and the git layer lookups carry most of seven heavy packages git calls | [`test-git-call-sources-decisions`](design-test-git-call-sources-decisions.md) |  | 58m<br>58m |  |
