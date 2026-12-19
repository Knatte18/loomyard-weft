```yaml
lens: fix-consistency
outcome: reported
```

I checked the change set against its sibling cards, the overview and its cross-references (fix-consistency lens), and found four disagreements.

1. **MEDIUM.** `10-farm-root-rules.md`, the `TestScheduler` paragraph: the new `weighFacts` subtable contradicts the sentence before it.
   - That sentence still says the functions' table "holds only what its subtests do not reach".
   - The added text then gives `weighFacts` rows for branches that, in its own words, "the existing subtests keep reaching" through `scheduler.weigh`.

2. **LOW.** `06-drift-cut.md`, step 2, "each already drives its producer over the rig's fixtures, so no card rewrites them": this is false for `TestJudgementGate`. It uses no rig fixture and builds `Deps{Paths: NewPaths(t.TempDir())}` itself (`internal/driftengine/judge_test.go`). D4 asks for each producer's test to be "its flow over the rig", and card 2 moves no judge-gate fixture for it.

3. **LOW.** `15-farm-cut.md`: "this card changes only the tests its **Edit:** group names" disagrees with step 3. Step 3 lists `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`, an external `farmserve_test` test, among the tests "each trimmed to the rule its background cites", but the **Edit:** group omits it. Card 14 already trims that test, and step 3 does not say so.

4. **LOW.** `00-overview.md`, line-budget table, `cmd/lym` row: its cells do not fit the column headings. "Net lines the earlier cards add" holds "915 removed, about 350 back as helpers, the table at most 550" although card 1 has no earlier card. "Lines the cut card removes, at least" holds "its own fold", which is not a figure.

The renumbered card references and ranges I compared agree with the new Card Index. No throwaway repository was created.

Tool calls: one `grep` for `writeBoard`, config `t.Setenv` and the package clauses in `internal/beamcli` tests. My context did not show which of those files are external, which decides whether card 33's step 4 conflicts with its new external-side sentence; it does not.
