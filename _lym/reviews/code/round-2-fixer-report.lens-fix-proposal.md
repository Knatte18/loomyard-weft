```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the F7 and F8 proposals that the fix carried out as written.

no findings

What I tried to break:
- **F8 comments:** both hold in the code. `checkStart` (`internal/shuttleengine/tenter.go:216`) lifts only `guard.gitWrites` when Landlock is missing, so a writable per-user state directory still refuses the start. The replay row's fake report lists nothing writable.
- **F7 test names:** the three named test functions are all added by this branch, and the prime row is in `TestTentReach`.

Extra tool calls:
- grep of `checkStart` and `LandlockMissing`: my context held only the test file and `tentGuards`, not the refusal logic the F8 comments describe.
- `git diff 7629bfb84..HEAD` on the `internal/tenting` tests, filtered to function lines: my context did not show which named tests this branch adds.

I created no throwaway repository.
