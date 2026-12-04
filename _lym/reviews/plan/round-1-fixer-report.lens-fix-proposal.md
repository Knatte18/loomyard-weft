```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal lens: for each finding the fixer fixed as proposed, I tried to build a case where the reviewer's proposal is wrong. I created no throwaway repositories.

**Finding 1, MEDIUM, F3 (card 9, scan match rule).** The widened rule misses the most common way a level variable is named.
- **Changed text:** the second bullet flags a string-literal level only when the other operand is "a conversion to `stopclass.Level` or `dobbyengine.AutonomyLevel`, or a selector or identifier named `Level`, `Autonomy` or `autonomy`."
- **Case that passes the scan:** `if level == "full"` or `switch level { case "halts": }`. The variable `level` is lowercase, so it matches none of the three names. The parse-only scan cannot see its type either. It therefore misses literal-vs-level comparisons in the plan's own naming style.
- **Evidence that `level` is the house name:**
  - card 4: `goDriver.level` and `Decide(ActionAcceptHeld, level, read)`
  - card 5: `Decide(ActionChase, level, true)`
  - card 8: `triageLine(level AutonomyLevel, ...)`
  - card 1: `lookupAsText` reads `level != AutonomyOff`
- **The bound statement misses it too:** the sentence the fix added to `pattern/PATTERN-autonomy-table.md` names only "two level-typed variables" and "a package-local constant with an operand not named for a level". So the PATTERN file would claim coverage the test does not have.
- **Possible change:** add `level` to the name list, or match any identifier or selector whose name ends in `level`/`Level` or `autonomy`/`Autonomy`. Then confirm against today's tree that it raises no false positive.

**Proposals I challenged and found sound:**
- **F2:** checked three cases and all hold under the new rule:
  - a conclusion with no fresh note, then a later `batch` note;
  - a level's failed post retried next tick;
  - a due-only line failing beside a fresh-note line.
- **F8:** `OutageBelowFull` and `OutageAtFull` differ only in the level during the outage. D8 drops level-based holds, so both collapse onto the gap-across-restart rows. `UnreadLevelHoldsNothing` sets `LevelUnread`, which card 8 renames to `ChainUnread`, so it maps to the chain-fails case.
- **F9:** the only writer of `Paths.Autonomy` is `orchcli/paths.go:34`, so no stamped or unchecked level reaches `WithLaunchFacts`.
- **F1, F4, F5, F6, F7:** no case found that breaks them.

**Out of lens, noted only:** the test docs at `internal/slackcli/wiring_test.go:63` and `internal/loomcli/pawlwiring_integration_test.go:24` still say "whether the orch's/beam's autonomy is on". These are siblings of F6's text that card 4 does not reword.

Tool calls:
1. Read `intake_test.go:280-380` and grepped `_test.go` files for "autonomy is on". My context lacked the deleted test's subtest bodies (needed for F8) and any test pinning F6's help text.
2. Grepped `WithLaunchFacts` callers and `Paths.Autonomy` writers. My context lacked the full writer set that F9's dropped fallback depends on.
