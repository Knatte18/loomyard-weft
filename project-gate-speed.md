# P2 Make the gates fast again

Rendered 2026-12-18 06:49 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 21h · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Cut the git calls of loomcli tests through a pure loom core and in-process reads**<br>• Restructure internal/loomcli the way fabricengine was cut: rules into loomcore, reads in process, broad flow tests | [`loomcli-test-restructure`](design-loomcli-test-restructure.md)<br>[Sketch](decision-loomcli-test-restructure.md) | raddle | Raddle-File | neve | `B [2]` | 17h<br>16h | loom, testkit, gate |
| T9 | **Run locally the tests a farm finalize call skipped**<br>• A finalize call on a farm peer leaves out the Landlock, subuid and toolchain tests; the landing runs them on the local machine. | [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md) | darn | Code-Bouncer | neve | `A [1]` | 15h<br>15h | gate, farm |
| T32 | **Cut internal/gatecli test cost in git calls, processes and sleep** | [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 20h<br>17h | testkit, gate |

## Ready (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T33 | **Measure gate parallelism on Neve at -p 4, 6 and 8**<br>• Research: does a higher -p and GOMAXPROCS shorten a whole-tree tier2 call on Neve without slowing the agents. | [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md) | darn · research |  | 1 |  | 15h<br>15h | gate |
| T35 | **Cut the import closure every test pulls in through tmuxkit**<br>• 273 of 274 test packages import tmuxkit, so a change to lymdirs, fsx or logger runs the whole tree. | [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md) | darn · solid |  | 2 |  | 15h<br>15h | testkit, gate |
| T37 | **Build pairs into hubforge templates once per test binary**<br>• Fixture git is 52 percent of seven git-heavy packages, most of it a pair built per test; build pairs into shared templates. | [`hubforge-pair-templates`](design-hubforge-pair-templates.md) | motif |  | 3 |  | 15h<br>15h | testkit, fabric, gate |
| T38 | **Read remote URLs and repository config in process**<br>• git config --list and remote get-url are 20 percent of the heavy test packages git processes, and run in production too. | [`git-lookups-in-process`](design-git-lookups-in-process.md) | darn |  | 4 |  | 15h<br>15h | git, gate |
| T39 | **Count I/O, page faults and context switches per test package**<br>• CPU time rises with load; add kernel child counts that hold across machines and loads to costkit. | [`costkit-kernel-counts`](design-costkit-kernel-counts.md) | darn |  | 5 |  | 15h<br>15h | testkit, gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **loomcli tests on shared hub templates; queue, parent push, reads and wiring rules into loomcore** | [`loomcli-core-landing-wiring`](design-loomcli-core-landing-wiring.md)<br>[Sketch](decision-loomcli-core-landing-wiring.md) | darn · light | T10<br>T4 |  |  | 0m<br>0m | loom, landing |

## Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Count direct process starts and timer waits in tests** | [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md) | darn · solid | T15<br>T30<br>T32 |  |  | 19h<br>19h | testkit, gate |
| T48 | **loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core** | [`loomcli-core-records-await`](design-loomcli-core-records-await.md)<br>[Sketch](decision-loomcli-core-records-await.md) | darn · light | T28<br>T10<br>T4 |  |  | 0m<br>0m | loom, pattern |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Decide on the fixture and git-layer findings of the git call sources study**<br>• Pairs built per test and the git layer lookups carry most of seven heavy packages git calls | [`test-git-call-sources-decisions`](design-test-git-call-sources-decisions.md) |  | 16h<br>16h |  |
