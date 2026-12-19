```yaml
lens: way-forward
outcome: reported
```

Way-forward lens review: I checked each refusal, stop, retry and recovery step the cards add, and whether its next step can succeed from the state it leaves.

**Findings**

1. **MEDIUM, cards 1 and 15 (D7 measurement): the retry has no bound and no next step.**
   - Card 1 says "A failed call is run again, and its figures are read only once one passes" (`01-measure-before.md:13`), and card 15 says "a failed call is run again until one passes" (`15-measure-after.md:13`).
   - The plan-time redundancy report lists `TestGateTest_LiveFlowsOverOneHub` and `TestGateCardVerify` as "failed" on this machine (`.scratch/test-redundancy-test-cut-gate-report.md`, "No coverage" list).
   - So the `--tier 1 ./internal/gatecli` call can fail every time. Card 1 runs before any change and cannot fix a failure at the base, so a re-run lands in the same state. The loop never ends and names no stop.
   - Fix: cap the re-runs, then stop and tell the parent which tests failed, or let the change description state the figures as unmeasured with the failing tests named.

2. **MEDIUM, cards 1 and 15: the commit step cannot succeed.**
   - Each card's only target is a git-ignored `.scratch/` draft (`01-measure-before.md:4`, `15-measure-after.md:4`), yet each sets `**Commit:** 1: measure-before` or `15: measure-after` (`01:21`, `15:21`).
   - The card leaves no tracked change, so the commit finds nothing to commit. That breaks the `N:` resume trail `loom-plan-spec.md` relies on ("The `N:` subjects are the resume trail").
   - Fix: drop the `**Commit:**` lines and say how the implementer ends a card with no commit, or fold the measuring into the first and last change cards.

3. **LOW, cards 1 and 15: the before figures go stale after a parent merge.**
   - D7 reads the before lines and counts "at the merge base the landing has". Card 1 reads them at the start (`01-measure-before.md:9-11`), and card 15 reads only the after figures (`15-measure-after.md:12-16`).
   - If the run later merges its parent, the landing's merge base moves, and nothing re-reads the before lines.
   - Fix: card 15 re-reads the before lines and counts at the merge base as it stands then, and keeps card 1's tier1 cost figures.

4. **LOW, cards 11 and 14 (D6 redundancy run): a failed run has no next step.**
   - Each card says "Run `go run ./cmd/testtiming -redundancy …` first" (`11-gatecli-deletions.md:26`, `14-reportengine-deletions.md:19`), but neither says what to do when the run exits non-zero or writes no report. For example, the run holds a gate slot, and a slot wait can time out.
   - The only recovery named is for a run that lists a new candidate (`11:56`, `14:24`).
   - Fix: on a failed run, delete from the plan-time candidates the card already lists, and say so in the change description.

One other point, not a defect: card 10's new `TestFarmPair` assertion for `ssh://alice@127.0.0.1:1` (`10-farm-tier1-flows.md:44-46`) reaches the refusal in `internal/gatecli#resolveSSHTarget` (`internal/gatecli/farmssh.go:147-151`). That refusal names a way forward, and the asserted substring matches it.

**Tool calls**
- grep "logs in as" in gatecli production files: my context lacked where the non-farm-user SSH refusal is raised and whether it names a way forward.
- `farmssh.go:130-160`, plus a grep of websterengine and websterverbs for empty-commit handling: my context lacked the refusal text and whether a card with no tracked change can commit.
