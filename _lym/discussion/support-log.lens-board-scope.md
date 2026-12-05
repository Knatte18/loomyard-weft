```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record's fit with the board for `language-as-config`.

**Findings**

1. **MEDIUM, class `decision`** — D1, Open risks: the record reads "one config entry" as a row in lym's own shipped table, with no hub config and no hub override.
   - Evidence: the entry's operator decision says "Adding a language is about one config entry", and its Open list names "shipped with lym, in the hub's config, or both with a hub override" as unsettled.
   - Under D1, adding a language takes a lym change and release. The record lists this as an open risk, but the answer turns on what the operator meant.
   - Question for the parent: is a row in lym's shipped table, with no hub override, what the operator meant by "one config entry"?

2. **MEDIUM, class `design`** — D4: the record leaves out an entry goal point.
   - Evidence: the entry's Idea lists "the test command, the result format (JUnit XML or another named parser)" among the descriptor's fields. D4 keeps the counter and results at tier level, and the tier command also stays in `gate.tiers`, so no row field covers either.
   - D4 gives its reason (one hub runs several runners), but nothing in the record says the entry's goal point is met another way.
   - Suggested fix: state in D4 that the test command and result format are met by the tier keys a hub already sets, and that a new language needs none of them in its row. Or give the row a default counter and results.

3. **LOW, class `design`** — D3: the entry asks for code "behind one adapter seam", and D3 builds one registry per concern instead.
   - Evidence: the entry's Idea says "code stays only for what no descriptor field can say, behind one adapter seam". D3 makes the row's kind names the single seam, with eight registries behind them.
   - The rationale is given. The record should still say plainly that "one seam" is read as "one place a language picks its adapters", so the reviewer does not count it as left out.

4. **LOW, class `consistency`** — D9 and Scope: work moves into this task from a task that still holds it.
   - Evidence: the drafted `python-plan-glyphs` body takes "every .go- or .cs-keyed plan check it touches … reading a language table row". D5 puts that same work in this task.
   - D9 has the parent rewrite the draft, so this is not a conflict once that happens. Until then, both entries claim it. The open risk covers only the drafts' citations of `gateslot.ScoperRow`. The risk line should also name this duplicate claim, so the parent's rewrite drops it.

**Entry goal points**

| Goal point | Met? |
|---|---|
| One descriptor that is data and that every language-aware part reads | Met (D1, D2, D5) |
| File extensions | Met (D2 Files) |
| Test command | Not met (finding 2) |
| Result format | Not met (D4, finding 2) |
| Impact rule | Met (scope kind, D3) |
| Red-first's way of running base code under head tests | Met (red-first kind, D3) |
| Farm toolchain and dependency spec | Met (D2 farm block, D3) |
| quarry alphabet | Met (D2 Plan, D8) |
| Go, C#/.NET and Python as three entries | Met (plus `none`) |
| Code only behind one adapter seam | Partly met (finding 3) |
| Open: what is data and what is an adapter | Met (D2, D3) |
| Open: where the descriptor lives | Settled by auto-pick (finding 1) |
| Open: how the python drafts are rewritten | Met (D9) |

**Entries, peers and parent commits checked**

| Item | Result |
|---|---|
| `python` project (stop until languages are config; drafts rewritten or replaced) | Consistent with D9 |
| `pytest-counter` | No conflict (D4, D9 leave it standing) |
| `python-red-first`, `python-farm-toolchain`, `python-farm-deps`, `python-hub-docs` | No conflict once the parent rewrites them per D9 |
| `python-plan-glyphs` | Duplicate claim until rewritten (finding 4) |
| `quarry-v050-tagged` | No conflict (D8) |
| `gate-test-refuses-without-tier0` | None |
| Peer `gate-target-list-read-cost` | Overlaps only in `internal/gatecli` text; none |
| Peer `full-arbiter-rulings` | Edits the `PATTERN-sole-parsers` background, which this record also changes; shared bookkeeping, none |
| Peer `area-host-exits` | None |
| Parent commits | `lym loom peers` listed none |

**Decision notes:** none exists for `language-as-config`, and no note was unreachable.

**Tool calls**

- `lym board find` for "Decision for language-as-config", to confirm no parent decision note exists; the parent's board list showed none, and this checks it by text.
