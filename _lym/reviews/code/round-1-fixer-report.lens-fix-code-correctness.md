```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix round's changed code for correctness (lens fix-code-correctness).

1. **LOW**: `lymnet/peerengine/start.go#ramRootSizeReason`, `max(difference, -difference) <= ramRootSizeToleranceMB`.
   - **Problem:** the tolerance also swallows a size the operator set.
   - **Trace:** the record is at 16384 and the operator runs `lym peer ram-root 16500` on a farm-user WSL machine. `SizeRAMRoot` gives 16500, the difference is 116, and `""` is returned. The verb adds no note, `lym peer start` names no Windows script, and the root stays 16384.
   - **Contradicted text:** the `ram-root` Long text in `internal/peercli/cli.go` still says it "names that script as lacking while its RAM root differs". `internal/peercli/doc.go` likewise says "a Windows script whose RAM root differs".
   - **Possible change:** apply the tolerance only when `size.OverrideMB == 0`, since memory drift cannot move a set size. Alternatively, say in both texts that a difference within 256 MB does not count.

2. **LOW**: step 1's PowerShell in `lymnet/peerengine/windowssetup.go`, `$have=[int64]($hostmb/2)`.
   - **Problem:** this missing-key default never changes the outcome, so no test can pin it.
   - **Trace:** `$gb` is at least `{wslgb}`, which is at least 22 (a 16 GB root, one 2 GB slot and 4 GB). It is also at least the host's GB less about 9. So `$gb*1024` exceeds `$hostmb/2` on every host, and a missing key is always raised.
   - **Effect:** behaviour is correct. The `rem` line and `docs/gate-farm.md` ("where the present value is smaller, a missing key counting as WSL's default") describe a comparison that can never leave a missing key alone.

I found nothing else wrong in these, traced by reading:
- the matched-low, matched-high, unreadable and missing-file cases of step 1
- the step 9 `case` guard with an empty `r`
- the `{meminfo}` placeholder
- the `runRAMRoot` bound for own-user, non-WSL and WSL farm-user machines
- the `fitSize` lock, since `warnUnfit` already takes the same mutex from that path
- the new `ram_root` assertion

Tool calls: none.
