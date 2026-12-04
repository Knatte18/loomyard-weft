```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (fix-proposal lens).

no findings

- **F13 (fixed as proposed):** I built no case where the proposal is wrong.
  - The new timeout bullet matches commit `72e1b0aca` and its `Loosened-Check:` trailer (500ms to 3s, 175 s tier1 run, `-p=4 -parallel=12`).
  - The replacement Tests sentences match `TestRunFarmFallsBackAndRerunsLocally`, including the silent barred tier under auto, and `TestNotePlacement_LogsTheMachineAndCause`.
- **F13 additions:** the rewritten `TestChooseMachine` sentence and the farm-down stderr sentence agree with the test and with the comment on `placed`.
- **F11 and F12 (fixed differently):** I also checked what their wording drops. The grant-beats-a-move rule and the rule that the last weighing of both machines is kept when the farm goes down are both still stated on `placeTier` (`internal/gatecli/farmchoice.go:76-77`). The merged `runlog.go` comment keeps both nil cases.

Tool calls:
- `git diff` of `internal/gatecli/test_integration_test.go` from the merge base, filtered by grep (no output, since the pattern missed `500ms`): my context lacked the timeout change.
- `git show 72e1b0aca`: my context had the commit message but not the test hunk.
- `grep` of the comments on `placeTier` and `placed` and of `PlacementRecord`: my context lacked those comments, which now carry the rules F11 removed from `doc.go`.

I created no throwaway repositories.
