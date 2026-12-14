```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the fix commits and the change description agree with their surroundings and cover each finding's whole set.

Unchecked sets: none. I searched the F1, F6 and F7 sets; F3, F4 and F5 are single sites, and F2 is the parent's.

1. **MEDIUM** (F1's twin was left as it was): `_lym/landing/summary.md`, under "What changes", the `farmwire.FarmCommand` bullet.
   It still says `farm` is "the word every farm mode now opens with" and that the server uses it "to probe an update and to restart into one".
   After F1, `restartAs` (`internal/farmserve/restart_linux.go`) builds the bare `serve … -swapped` form with no `farm` word, so the sentence is false.
   The same claim was corrected in `internal/farmwire/pairing.go` but not here. Run `lym loom validate-description` again after editing.

2. **LOW** (F7's set): the file header at `internal/farmlisten/update_test.go:1`.
   It still reads "a farm whose build differs from the farm server binary beside its lym".
   This is the same stale "beside lym" wording F7 renamed the test for; the listener now sends its own lym.

3. **LOW** (F6's set): the `receiver` comment at `internal/farmlisten/release_test.go:29`.
   It reads "a machine holding old binaries", but `newReceiver` sets only `Lym` as an installed binary, and a release now carries lym alone.

4. **LOW**: `_lym/landing/summary.md`, "What the tests hold".
   It does not mention the new `cmd/lym` `TestFarmModeArgs`, which pins the bare `serve` and `--probe` forms that the migration depends on.

Tool calls, all for text my context lacked:
1. Grep of the docs, PATTERN and package docs for the restart and serve forms, plus `main`'s dispatch comment in `cmd/lym/main.go`: only lines 1–60 had been read.
2. Grep for the word "binaries" in the release, deploy and farm packages: the earlier search matched only "the binaries".
3. Broad grep for stale "beside lym" wording: not searched before. The output was too noisy to use.
4. The same grep, narrowed.
5. The `receiver` helper in `release_test.go`: not read before.

I created no throwaway repositories.
