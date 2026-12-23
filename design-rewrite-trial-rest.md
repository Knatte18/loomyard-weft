# Finish the comment rewrite pilot: short again with the new points, then long

`rewrite-trial-rest` · Task · enhancement · draft

## Goal

Finish the pilot of `lym rewrite` with the operator, and end with the settings they approve for the rewrite of the whole repository.
You are the coordinator: the operator works with you in this pane.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else;
the path starts at the hub, the directory this worktree lies in.
It is your whole instruction for the rewrite, but for the scope and the settled points below.

## When to release

Release this task once the installed lym holds `4c5459cd0`, the landing of `rewrite-worker-points`:
the new points and each round's own default rate come from the installed binary.
A wait on the board cannot express that, since the landing comes before the install.

## Settled with the operator in the first pilot, `rewrite-trial`

- The rounds are `short` and `long`, with no `doc` round, and test files are included.
- The focus: cut text that says how the code works, who calls it, how it can fail or what other packages do,
  and keep every fact a caller needs.
  The worker prompt now says this in its six points.
- The models: `haiku[medium]` for `short`, `sonnet[medium]` for `long`.
- The added cost of Haiku is fine as long as its peaks stay under 100k tokens of context.

The operator has not approved the `short` round, and `long` has never been run.
The first pilot restored `internal/termwindow` and `internal/friction`, so this one starts from the original text.

## Scope

Run each round as the coordinator text's pilot does: show the operator the diff,
and set right what they dislike until they approve the round.

1. **`short`** on `internal/termwindow`, `internal/friction` and one package none of the six points was written from.
   This is the first trial of point 6, on keeping a fact when a sentence that breaks a rule is cut.
   Look for the facts the first pilot lost:
   - `windowsTerminalArguments` is for WSL (`wsl.exe`);
   - `EnsureDir` only logs a failure;
   - `copyTempSuffix` keeps no note extension because a scan of notes passes over it.
2. **`long`** on `internal/termwindow`.
   Its model, effort, `--rate` and the six points are all untried there.
3. **The settings** for the whole repository: the focus, the model and effort of each round, and the `--rate`.
   Give them to the operator, and post the ones they approve to the parent orch.

The rewrite of the whole repository is a later task, which waits for this one and runs with no other run in flight.
