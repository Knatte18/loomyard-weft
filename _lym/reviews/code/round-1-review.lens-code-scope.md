```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the Goal points it builds.

**Decisions.** The record is a decision record alone with no `Added after Discussion` entries, so the decisions are the Goal points of board entry 3165:
- **G1:** when the only mismatch is a release the deploy is carrying to the farm, the gate call waits for that release to arrive and then runs, instead of refusing.
- **G2:** it refuses only when no deploy is in flight, or when the wait passes a bound, naming the stuck deploy.
- **G3:** it widens what efe698cce did for the release gate to every farm-hosted call.

**Per change:**
- **C1** `lymnet/farmcore/route.go:65-69`, the new `ReleaseWait` constant (30 minutes): traces to G2, the bound.
- **C2** `internal/gatecli/farmchoice.go` `decideRoute`'s grace switch and the new `waitsOutRelease`, with the release gate excluded: traces to G1 and G3.
- **C3** `internal/gatecli/farmchoice.go` `failPlacement`'s added stuck-deploy cause: traces to G2, naming the stuck deploy.
- **C4** the doc comments in `farmchoice.go` (`decideRoute`, `waitsOutRelease`, `failPlacement`), `internal/gatecli/farmdoc.go` and `docs/gate-farm.md`: forced by C2 and C3.
- **C5** `internal/gatecli/farm_test.go`, the old two-key check made into two lack-age rows: forced by C2.

**Per decision:**
- **G1:** built by C2.
- **G2:** the bound part is built by C1 and C3; the "refuses when no deploy is in flight" part is built by no change (finding 1).
- **G3:** built by C2. It also reaches calls on a kept-off row, which wait for peers in the same way. That is a fair reading of "every farm-hosted call", so it raises no finding.

**Findings**

1. MEDIUM, class `scope`, at `internal/gatecli/farmchoice.go` `waitsOutRelease`, in `decideRoute`.
   Summary: G2's "refuses only when no deploy is in flight" is not built. The diff reads no deploy-in-flight state, so the longer grace keys only on the listener's `AwaitsOwnRelease` mark. That mark also holds when no deploy is running:
   - The deploy's release gate failed and the deploy exited. Lym stays installed and no release is written (`tools/deploy/main.go:129-137`).
   - The lym was installed by other means on a production machine that holds its own release key.

   In both cases every farm-hosted call waits the full 30-minute `farmcore.ReleaseWait` instead of refusing at once. The bound restarts from `DownSince` on each new farm connection, so the wait can repeat. The cause text then calls the deploy "stuck", although the deploy has already ended.

   Evidence:
   - `lymnet/farmlisten/update.go` `awaitsOwnRelease`: it requires only production, own trust and no held release of the installed build, and reads no deploy state.
   - `lymnet/farmlisten/state.go:260-267` `stampDownSince`, together with `accept.go` `greet`: each connection starts a fresh `Farm`, so `DownSince` restarts.
   - `_lym/landing/summary.md`, Design decisions, first bullet, claims the mark is "the window a deploy is in".

   Fix: either have the deploy record that it is in flight (for example a mark that `tools/deploy` holds from install until signing or failure) and give the `ReleaseWait` grace only while that mark stands, or defer to the parent to rule that the mark is an accepted stand-in.

I made no tool calls and created no throwaway repositories.
