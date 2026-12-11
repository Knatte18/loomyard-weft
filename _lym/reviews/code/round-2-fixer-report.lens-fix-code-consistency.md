```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F9/F10/F11 change set.

Sets left unchecked: none (F9 callers, F10 red-first temp-root runs and the F11/doc set were each searched).

1. **MEDIUM**: the F10 check misses the .NET base checkout.
   - Changed text: `checkoutReachRefusal`, called only from `checkoutRedFirstCall.run` in `internal/gatecli/redfirstcheckout.go`, and the new sentence at `internal/gatecli/doc.go:27`, "A red-first run in a checkout of the base makes a second check start there before its first tier."
   - Evidence: `internal/gatecli/redfirstdotnet.go:92-125` is a third checkout kind (`RedFirstDotnetCheckout`). It makes its own `red-first-` temp directory, exports the base, sets `run.checkoutRoot = checkout` and calls `c.runTiers` with no probe.
   - Effect: a policy without the temp-root grant still fails each .NET tier run inside tenter with no cause or approve line, and the doc sentence is false for .NET. Its probe must fit that path: .NET passes no `junitFile` there, but its build writes inside the checkout.

2. **LOW**: the F11 gap is stated in the `shuttleengine` docs but not in the two sibling docs the fix edited.
   - Changed text: `internal/gaterun/doc.go` (the confinement paragraph, ending "tenter ends every process in its PID namespace once the line ends") and the rewritten line in `internal/gatecli/doc.go` (~735), "That kill then sees none of its processes; tenter ends its PID namespace when the shell ends."
   - Evidence: both promise cleanup by the PID namespace with no condition. The new sentence in `internal/shuttleengine/doc.go:78-79` says that without the namespaces layer a timeout or cancel leaves the program's group running. Both docs describe gate shells, where `timeout_min` does exactly that.

3. **LOW**: the exit list in the doc comment of `checkoutRedFirstCall.run` is stale.
   - Changed text: the `checkoutReachRefusal` call added to `run` in `internal/gatecli/redfirstcheckout.go`.
   - Evidence: the comment lists when the verb exits 1 (no installed packages and no build step that makes them, or a run that judged none of its tests). It does not list the new refusal of a failed check start in the checkout.

Outside this lens, not a finding: the Go overlay red-first (`internal/gatecli/redfirst.go:344`) also puts files that the confined `go test` must read (`-overlay=`) under lym's temp root, with no probe. F10 asked only about the checkout.

Tool calls (no throwaway repository created):
- grep for `NewShellChild`, `Line`/`LineWithEnv` callers and `checkoutRedFirstCall` users: my context held only the pre-change gate callers, not the repo-wide set.
- grep of code and docs for tenter, check start, temp root and process cap wording: the sibling docs were not in context.
- grep for temp-directory and `checkoutRoot` sites, plus spans of `redfirst.go` and `docs/overview.md`: the other red-first kinds were not in context.
- spans of `redfirstdotnet.go` and `redfirst.go`: neither run body was in context.
