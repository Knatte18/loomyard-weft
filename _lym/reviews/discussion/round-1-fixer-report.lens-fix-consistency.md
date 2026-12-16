```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: checks that each changed sentence in the decision record still agrees with the parts it touches.

Sibling checks that agree:
- D2's Bound now lists the slug as caller text. That matches D2's request fields, D3's new slug rule and the PATTERN-changes phrase "caller text only in typed fields".
- The Scope bullet for `internal/driftcli/` and `internal/loomcli/drivewiring.go` matches D3 and D7.
- D4's existing way-forward and Bound sentences ("a key added later with one of these categories") cover the new Guard bullet without further change.
- D7's "a daemon that stops ends its live sandbox children" agrees with the new "That driver outlives the child and the daemon's stop, by design."
- The tier 0 criterion now tags D2 and D6, and the smoke criterion tags D3. Each new row matches its decision.

Findings:

1. LOW — D6's rewritten first paragraph ("`.lym/` of its code worktree, which holds its logs and loom and shed state") and new Bound ("Under `.lym/` it reads only `logs/`, `loom/` and `shed/`").
   D6's Rationale was left as it was. It says "a sandbox run's findings, gate output and halts are in these files". The fix narrowed `.lym/` to three subdirectories without checking that gate output still lies within the readable set.
   Evidence: `internal/gateslot/wait.go:35` and `internal/gateslot/pool.go:57` put a worktree's gate wait records under `.lym/gate/`, which the new Bound refuses. I did not find where gate reports themselves are written, so this rests on the Rationale now claiming more than the Bound admits.
   The fix should either name the subdirectory that holds gate output in the Bound's admitted set, or drop "gate output" from the Rationale.

2. LOW — D3's new sentence "`drift defer`'s caller check also admits a caller that `sandboxhub.RunMayWrite` permits …".
   Its twin in the code-facing text was left unstated: `callerBy` (`internal/driftcli/amend.go:119-122`) records any non-empty strand as `driftengine.AmendedByParent`. A sandbox caller admitted by the new permit would therefore be recorded as the run's parent. D3 does not say what `callerBy` records for such a caller, though D3 now names `callerBy` as a site it changes.
   The fix should add a clause saying what the deferral record names for a sandbox-permitted caller.

Tool calls beyond context:
- grep for `.lym` gate and halt paths: to see whether gate output lies outside D6's new `.lym/` subdirectory set.
- read of `internal/gateslot/wait.go` and `gateDirName`: to confirm that `.lym/gate/` holds gate state.
- grep of `internal/gatecli/detachfixer.go` for `reportPath`: to find where gate reports go. Inconclusive.
- grep for the detached fixer's directory: inconclusive, no output.

I created no throwaway repositories.
