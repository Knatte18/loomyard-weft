# A githubclient test failed once in a plan verify and passed on rerun

`githubclient-flaky-test` · Task · bug, testkit · running · Code-Burler-Review

## Seen

During the `weaver-tuning-bench` run, the plan-level verify failed once on an `internal/githubclient` test that passed on the rerun
(`docs/research/weaver-tuning-bench.md`, `83db39c3c`).

## Idea

Find the test and the cause of its flake, such as timing, a shared port or global state, and fix it.
