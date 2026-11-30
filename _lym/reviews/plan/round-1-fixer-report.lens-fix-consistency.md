```yaml
lens: fix-consistency
outcome: reported
```

Checked whether each changed sentence still agrees with the cards, decisions and criteria around it, and whether any change left its twin elsewhere unchanged.

- MEDIUM: `00-overview.md`, the "One shape of core rule" bullet. It says "Every verb this part moves runs as a core flow through `runRule`" and that each read between two decisions is "a field of a phase the rule asks for". Card 9 was edited only to move `ActionWeftPull` and `ActionResetHard` into Uses, so it still keeps `ReadParentTips` in the judge shape the ruling bars. Its Intent says "`ReadParentTips`' relation a core judge". `ParentRelationNext` returns `readNext string` ("behind", then "ahead"), and "the engine makes each ancestry read only when asked". The overview's Card Index line 9 also still says "judge the parent relation in the core". The overview's own list of flows leaves `ReadParentTips` out, so the two disagree. Either recast `ReadParentTips` as a flow with phase fields for the two ancestry reads, or narrow the overview's "every verb" claim and state why a read-only verb keeps a judge.
- LOW: `06-replay-classification.md`, the `Weft` group bullet. It moves the kept rows' commits from `_lym/shed/neve/` to the directory `RunDirForTest(location, "neve")` names. The row that card 6 also makes its weft seam test, `A run's commits are set aside under tags when the entry is done on origin and the rest replays`, still asserts `gitkit.LsFiles(t, weft, "_lym/shed/neve")` is empty (`replay_integration_test.go`, after `:371`). That assertion has to follow the new directory, or it passes vacuously.
- LOW: `00-overview.md`, the shared decision "Every engine branch a core judge feeds keeps a test". Its "core judge" wording is left over from the shape the new "One shape of core rule" bullet replaced.
- LOW: `03-run-record-seams.md` ImpactSummary. It still reads "two partial test installs in `internal/fabricengine` fill the new fields", but the F4 change also adds `StatusFile` to `newTakeoverFixture`, and `StatusFile` is not one of this card's new fields.

No further tool calls made.
