```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round-1 fix change set against its siblings, docs, comments and tests.

**Finding sets left unchecked:** none. F2 and F3 are single sites with no set to rerun.

**Findings**

1. **LOW**: the F1 behaviour change has a twin that was left as it was.
   - `internal/gatecli/farmdoc.go:123-125` says of a finalize call: "It reruns the run here when no peer takes it, and once more here when that rerun is a farm fault."
   - A passing peer rerun with skips that cannot be selected now also runs here. The `runFarm` doc comment says so, but the package doc does not.

2. **LOW**: the new release-wait sentence in `docs/gate-farm.md:676-677` is too broad.
   - It says "A farm-first call, and a `--gate finalize` call under `auto`, waits at most two minutes for the release and then runs on the sender's machine."
   - On a machine that keeps the language row off itself, such a call has no local candidate. It waits up to `farmcore.ReleaseWait` and never runs locally (`decideRoute` and `DecideRoute`: `holds := !decision.LocalCandidate || ...`).
   - The paragraph's own first sentence, at lines 668-669, puts kept-off rows in the long wait, so the two sentences disagree.

3. **LOW**: the F8 rewording missed members of its own set. Each still describes one run's own wait, or one rerun.
   - `internal/gatecli/farmchoice.go`, the `decideRoute` doc: "So does a farm-first run while waited, the time it has waited for one, is under farmcore.FarmFirstWait." For a finalize call, `waited` is the wait shared over its runs.
   - `lymnet/farmcore/route.go:106`, the `DecideRoute` doc: "waits the same way until it has waited FarmFirstWait."
   - `internal/gatecli/farmroute.go`, the `markRerun` doc: "as the tier's one rerun after an attempt with no standing result." A finalize call can mark a peer rerun and then a second rerun on this machine.

**Tool calls**
1. Grep of non-test Go for the one-wait, farm-first-host and one-rerun wording (F8): my context held only some of those files.
2. Grep of docs, contracts and the gatecli text files for release-wait, repeat and rerun wording (F1, F5, F6, F7): those sites were outside what I had read.
3. Grep for the old move-line text and for finalize mentions across the hub docs, plus a read of `farmskips.go:53-80` (F4, F5): my context held only fragments.
4. Read of `farmdoc.go:108-160` and `docs/gate-farm.md:1078-1100`: neither span was in my context.

I created no throwaway repository.
