```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each review proposal the fixer carried out as proposed, through the fix-proposal lens.

Findings:

1. **MEDIUM** — F15 as proposed, carried into the `pattern/PATTERN-fabric-boundary.md` Review bullet (Acceptance criteria). The bullet lists three sentences to rewrite. Store housekeeping's opening premise also becomes false, and the bullet leaves it out.
   - The PATTERN says "Housekeeping is no destructive primitive under the destruction chokepoint above" and closes "That is why it lives in its own file and not in `destroy.go`, and it holds none of the destructive guard's banned tokens." (`pattern/PATTERN-fabric-boundary.md:162-172`).
   - With D3, housekeeping makes an irreversible delete on origin. With D5, its local deletes drop the last copy of tags that origin no longer holds.
   - Rewriting only "stays fetchable from origin" leaves the bullet's own argument for keeping housekeeping outside the destruction chokepoint resting on a false premise.
   - The Review bullet should also ask for that premise, and for the "That is why it lives in its own file" conclusion, to be restated. The new justification is that the leased, token-scoped exemption is the gate, not the claim that housekeeping is no destructive primitive.

2. **LOW** — F14 as proposed, in the Constraints bullet and the `internal/reportengine/doc.go` Review bullet. The bullets now say a run leaves the report "once origin expired its tag and this machine's compaction has dropped its copy". On a machine that never held a local copy, there is no compaction drop, yet the run leaves the report as soon as origin expires the tag.
   - Evidence: `RecordsArchiveTags` lists local tags first and origin's after (`internal/fabricengine/snapshotrecords.go:224-243`), so a machine with no local copy relies on origin alone.
   - The condition should read "and this machine holds no local copy".

3. **LOW** — F11 as proposed (option one, the round cap), in D4. It leaves "The verb hands the operation the tags in batches of a fixed count." with no stated purpose: the Windows bound now rests on the round's cap.
   - The D3/D4 criterion still requires "more old tags than the verb's batch count", while the gitrepo criterion now pins the round cap.
   - A reader cannot tell which count bounds the command line or why the verb batches at all.
   - D4 should state what the verb's batch count bounds, such as how many requests one operation call queues, or drop the verb batching and move the criterion's "more than the batch count" to the round cap.

The other proposals carried out as proposed (F1, F2, F4, F5, F6, F7, F8, F9, F10, F12, F13): I built no concrete case where they are wrong.

Throwaway repositories created: none.

Tool calls:
- grep of `cmd/lym/destructiveguard_test.go` for the allowlist and housekeeping rows, plus `pattern/PATTERN-fabric-boundary.md:160-175`: my context held only the PATTERN's line numbers from the fixer's grep, not the full Store housekeeping text that F15's proposal had to cover.
