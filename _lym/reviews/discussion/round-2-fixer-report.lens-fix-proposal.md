```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each review proposal the fixer carried out (fix-proposal lens).

Proposals checked: F1 (wake-restart move), F2 (`Wait` excepted), F3 (loop flow rows), F4 (red-first diff cases), F5 (figures file and `--no-carry`).

1. MEDIUM. Changed text: D7, "...into the run's tracked file `_lym/landing/test-cut-figures.md` (new) and commits it, and the `Describe` writer copies those rows into the change description,\nbefore any card that changes the six packages runs, since..."
   Summary: the proposal put the `Describe` clause in the middle of the old sentence, so "before any card that changes the six packages runs" now also reads as applying to the Describe copy.
   Evidence: Describe is the run's last content-producing step, and the review itself says so (loom-final-summary-spec.md: "That step is the `Describe` row ... It writes `_lym/landing/summary.md`"). It can never run before the cards. Only the write and commit of the figures file must come before them. The Describe clause belongs in its own sentence after "newest row per tier".

2. LOW. Changed text: D7, "the run's tracked file `_lym/landing/test-cut-figures.md` (new) and commits it".
   Summary: "commits it" does not say which repository. `_lym` is its own git repository, owned by the loop, not the project tree, so a card coder may not be the one that can commit there.
   Evidence: `git -C <worktree>/_lym ls-files` lists `discussion/decision-record.md` and others, so `_lym` is a separate repository. The fixer's instructions say "The records under a `_lym` path are owned by the loop ... nothing here ever authorizes an `_lym` commit". Whether a card coder may commit under `_lym` is unverified; I did not read the coder's brief.

3. No finding on F1. Leaving out a "restepped" input is safe: `repairCount` and `lastRestepAt` use the same filter (driverules.go:274, :287), so a count above 0 always comes with a last re-step. `wakeRestartGap` sits in driverules.go:27, not in the wait-file-listed drive.go, so the D2 duration bound holds.

4. No finding on F2, F3 or F4. The F3 rows match existing cases: the pause hold (drive_test.go:731), the hand-over order `notify, release, spawn` (:745) and the failing successor spawn (:760). The F4 diff cases need real git through `gitrepo.ChangedPaths` (redfirstgate.go:212), which fits `tier1`.

No throwaway repository was created.

Tool calls:
- Read drive_test.go:725-765, `_lym` ls-files and the code-review rubric's `_lym/landing` lines. My context lacked the hand-over and pause case shapes and whether `_lym` is its own repository.
