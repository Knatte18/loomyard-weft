```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix's change set.

I traced each changed function and branch and each added test, and found no wrong result, broken caller or test that would pass with its defect in place. One minor point:

- **LOW**: the new generic way forward in `internal/loomcli/wiring.go` (the `batcher.Named` error branch), and its twin in `configLoadError`'s `file == "batcher.yaml"` case in `internal/webstercli/wiring.go`.
  - **Summary:** both say "fix webster.batch_profile or the batcher.yaml profile it names", even when the fault is neither.
  - **Evidence:** `batcher.Named` first runs `loadConfig`, so a batcher.yaml that does not parse, or whose `profiles:` is a list, reaches this text although no named profile is at fault.
  - **loomcli only:** the branch does not check `configengine.ErrInvalid`, so an unreadable batcher.yaml is also told to fix a profile. `configLoadError` treats that case as transient.
  - The underlying error is still printed first, and the review's F2 proposed the loomcli text as written.

The remaining paths held:
- **`RetireActive`:** it takes the value node before `slices.Delete`. A scalar keeps the old `named "x"` line, and a sequence or mapping gets the new wording.
- **`ChoiceKeyNames`:** the two callers render the same text as before.
- **`configLoadError`:** the message for every other file is unchanged, and no test still expects `fix batcher.yaml under _lym/config`.
- **Moved `weaver.yaml` load:** the only non-test `wire` caller is `arm.go`. A load fault now refuses there, which is what F3 asked for.
- **New tests:** the wire rows for the unknown webster profile, the retired key and the unloadable weaver config would each fail without F2 or F3. The F5, F9 and F12 assertions would fail with their defects in place.

Not in my lens: a few test comments in `internal/websterengine` (`rebaseline_test.go:149`, `partition_test.go:92` and `:118`, `runlevel_test.go:1345` and `:1684`) still say "the active batchifier".

Tool calls:
1. One grep for old message strings and for non-test `.wire(` callers; my context had only the files already read, not a repository-wide view of either.
