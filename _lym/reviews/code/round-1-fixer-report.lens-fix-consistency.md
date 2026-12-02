```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 and F2 change set for agreement with its surroundings (lens fix-consistency).

No findings.

- **F1 assertion.** The new "poisoned" check agrees with the `poisonStatusFile` helper, which writes the same `"poisoned"` literal, and with that helper's doc line saying the read gate refuses before the loop persists. The surrounding step comments and the summary's loomcli bullet ("checks that a poisoned status file stops it and that its log names the invalid state") are still true. The bullet is simply silent on the new check, and that is not stale.
- **F2 summary edit.** The reworded `TestRunFarmAttempt` bullet agrees with the sibling bullet that says `TestRunFarmFallsBackAndRerunsLocally` still drives the low-free-space row. The design-decisions section's claim that `TestFarmRunCutMidRunRerunsLocally` stays is unaffected.
- **Stale twin.** Commit `c512a4160`'s message still repeats the "covered elsewhere" claim. History is not rewritten, so I raise no finding on it.

Throwaway repositories created: none.

Tool calls made: none. My context already held every changed file and the review.
