```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F16 change set agrees with the decision record around it (the fix-consistency lens).

No findings.

What I checked:
- **D4 Rationale bound (line 96):** "housekeeping is the one file that may call the operation" now matches the new D4 text, which checks the token ahead of the allowlist's early return and makes housekeeping's token row its only exemption.
- **D4 guard criterion:** it now names a whole-file allowlisted file, `boltsquash.go`, as failing on the new token. That matches the new D4 sentence, and the clause on every other banned token in `housekeeping.go` is unchanged and still agrees.
- **PATTERN-fabric-boundary Review bullet:** the added sentence agrees with D4. The Destruction chokepoint sentence after it, which names housekeeping's exemption beside the `boltsquash.go` leased push, still fits, because `boltsquash.go` keeps its whole-file row for its other tokens.
- **PATTERN-pair-remote Review bullet:** it names the guard as the enforcement inside `internal/fabricengine`, which holds unchanged.
- **Constraints (`PATTERN-fabric-boundary`):** unaffected.

One thing outside the change set, not a finding: the code comments in `cmd/lym/destructiveguard_test.go` (line 68, "A file on destructiveGuardAllowlist is exempt.", and lines 23-25 on the per-file allowlist) will need rewording when D4 is built. No Review criterion names that rewording, and these lines are not part of the fix.

I made no further tool calls and created no throwaway repositories.
