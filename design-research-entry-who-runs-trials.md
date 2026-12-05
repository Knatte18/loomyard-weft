# Research entry leaves unclear who runs trial programs and from where

`research-entry-who-runs-trials` · Task · enhancement, stencil, shuttle, process · running · Code-Burler-Review

Imported from [issue #396](https://github.com/Knatte18/loomyard/issues/396).

A research task asked its writer for standalone trial programs run outside every hub, real Claude Code sessions under `strace`, and working directories under `/tmp`.
The writer's standing lym instructions say the opposite on three points:
scratch files go under `.scratch/` and never a system temp directory,
a tool's behaviour is never learned from processes started in the shell,
and no operator is present to run a script from a host shell.

The writer followed the task, ran each program in the foreground from its own pane with `TMUX` removed from the environment, and said so in its report.
Deciding that cost time, and the earlier study's `run.sh` refuses outright when `TMUX` is set.

This is abnormal because a task and the standing instructions contradict each other and nothing in the research entry says which wins.
Make a research entry of this kind state who runs the programs and from where,
and say which standing rules the entry lifts (scratch location, shell-started processes, `TMUX` in the environment).

Provenance: task `area-account-dir-trial`, note `Darn-Write.md`.
