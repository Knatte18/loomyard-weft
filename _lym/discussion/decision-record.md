## Goal

```markdown
reedengine's stageLaunchScript writes each launched or revived strand's composed line, tenter wrap included, to <anchor>/.lym/reed/launch/<guid>.sh. The pane's shell runs outside every tent and sources that file only after its login shell boots. A tented process of the worktree that can write the anchor's .lym can replace the script in that window and run code outside tenter. Run reed-replay-rewrap accepted this gap because it predates that change and its goal named reed.json alone. To close it, write launch scripts under a directory that tenter's policy does not grant to sessions (named through internal/lymdirs), or type the whole wrapped line instead of a source statement. Either fix first needs a check of which directories the hub's _tenter policy grants.

The arbiter of run reed-replay-rewrap left this work outside the run when it ruled finding F9 of round 2 at Code-Bouncer: Accept the gap for this task and change no code. The fixer adds a statement to _lym/landing/summary.md under ## Design decisions: a revived or launched line runs from a launch script at <anchor>/.lym/reed/launch/<guid>.sh, and a tented process of the worktree may still rewrite it between reed writing it and the pane's shell sourcing it. The statement adds that closing this is left to a later change.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-c11ede -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run reed-replay-rewr-followup-f23a98: Accept the departure from PATTERN-lym-files for this task and keep the launch scripts under the per-user lym state directory in lymdirs.ReedLaunchDirName, as the board entry's design asks. The fixer changes neither PATTERN.md's entry line nor the rule lines of pattern/PATTERN-lym-files.md. It keeps the reed launch directory bullet, which may say the placement departs from the Durable and ephemeral state rule and the Machine-wide state rule, and why. It makes a new commit (never an amend) whose message ends with the trailer line "Pattern-Departure: PATTERN-lym-files — launch scripts are a worktree's never-tracked state placed under the per-user lym state directory, not under .lym, because the pane shell sources them outside every tent and a confined session can write its worktree's .lym".
<!-- /lym:ruling arbiter-r1-c11ede -->
