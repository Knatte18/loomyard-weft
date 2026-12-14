```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (F1, F3–F7).

1. **MEDIUM**: `_lym/landing/summary.md:13-14` (broken by F1's proposal). The change description still says the server restarts into an update with the `farm` word, which is now false.
   - The text reads: "`farmwire.FarmCommand` (`farm`) is the word every farm mode now opens with. The server uses it to start each runner and its commands process, to probe an update and to restart into one."
   - `internal/farmserve/restart_linux.go` now builds `[binary, serve, …, -swapped]` with no `farm`.
   - The F1 fix updated `pairing.go`'s "every farm server mode" but not this twin. The summary needs "restart into one" removed and the bare restart stated. Run `lym loom validate-description` after the edit.

2. **LOW**: `internal/farmlisten/update_test.go:1` (F7's proposal is too narrow). The file header carries the same stale wording as the test name F7 renamed.
   - It reads "covers what the listener sends a farm whose build differs from the farm server binary beside its lym."
   - The listener now compares against and sends the hub's own lym.

3. **LOW**: `cmd/lym/main.go`, the two package-doc lines added for F5. They give only the old `lymfarm` server as the reason for the bare forms.
   - The added text is "A farm server of the separate lymfarm program runs an update in those forms."
   - After F1, lym's own farm server also restarts in the bare `serve` form. A reader could therefore drop the bare `serve` case once no `lymfarm` farm remains, which would break every update restart.
   - `farmModeArgs`'s doc and `PATTERN-cli-cobra.md` both got the extra sentence; this one did not.

4. **LOW**: `internal/farmserve/restart_linux.go`, the argv line (F1's proposal lets the test be left out). No test fails if the restart goes back to the `farm` form, which is the break F1 reported.
   - `TestFarmModeArgs` covers only what lym accepts, not what `restartAs` sends.
   - The proposal's reason was that no stand-in for an old binary exists. A restart test can instead read the restarted server's `/proc/<pid>/cmdline` and assert that `argv[1]` is `serve`, with no stand-in.
   - The update integration tests in `internal/farmserve` already drive a swapped restart. I did not read them to confirm they expose the pid.

I built no counter-case against the F3, F4 or F6 proposals.

Tool calls (1 of 6): one `grep` over `docs/gate-farm.md`, `PATTERN-gate-farm.md`, the `farmserve` and `farmwire` docs and `internal/farmlisten`, for restart-form claims and the old test name. My context did not hold those files. I created no throwaway repositories.
