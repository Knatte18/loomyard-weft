```yaml
lens: fix-claims
outcome: reported
```

Task: check that each claim this round's fix added or rewrote holds against the code at HEAD (fix-claims lens).

**MEDIUM** — D3, the new sentence "A release is probed by running the installed `lym` with `quarry probe`".
- **Summary:** the probe runs the new release's own binary before it is installed, not "the installed `lym`".
- **Evidence:**
  - `internal/lymrelease/runprobe.go:1` reads "runprobe.go runs a new lym binary's probe".
  - `RunProbe` (`internal/lymrelease/runprobe.go:28-32`) runs `exec.CommandContext(probeCtx, lym, ProbeGroup, ProbeVerb)` on "the lym binary at path lym".
  - D16, in the same record, says a release is installed "only when verified against the trusted key, newer and probed", so the probe comes before the install.
- **Fix:** "running the release's `lym` with `quarry probe`". The conclusion still holds: the probe needs a real `lym` binary, and no module test builds one.

The fix's other claims hold:
- `farmkit.go:79` passes `langtable.Shipped()`.
- `TestKindRegistries_CoverEveryDeclaredKind` is at `internal/farmserve/language_test.go:68`.
- `Approve` overwrites `PublicKey` (`internal/peerengine/record.go:162`), and `pinHubs` keeps each kept origin's port (`record.go:281-291`).
- The D3 rationale says `lymbin` already builds the `lym` the probe runs. `internal/farmlisten/release_probe_test.go:52,75` shows this.
- The release tests that use `lymbin` sit in `farmserve` and `farmlisten` today, so keeping them in lym matches the code.

I created no throwaway repositories.

Tool calls:
1. Read `probe.go` and grepped which release tests use `lymbin`. My context had only the grep result for `probe.go` and nothing on how the release tests use `lymbin`.
2. Grepped where `ProbeGroup` runs and how `release_probe_test.go` uses `lymbin`. I needed the binary the probe actually runs.
3. Read the head of `runprobe.go`. I needed to confirm the probe targets the new release's binary rather than an installed one.
