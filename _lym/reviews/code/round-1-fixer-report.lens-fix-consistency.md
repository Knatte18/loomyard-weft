```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: whether the fix's changes agree with the text around them and the places they point to.

- LOW — `contracts/orchrole/orch-role.md:140`, the "Dobby's own lines" list. F2 added an After landing bullet for the empty landing's line. But the twin routing sentence here still covers only the motif line: "A motif run's landing line says its entry is now a Sketch: follow it up under After landing." It says nothing about the empty landing's line, which is now a hand-back that always wakes the orch. A reader triaging an incoming line finds no route to the new bullet. Evidence: `orch-role.md:140` against the new bullet at `orch-role.md:277`.
- LOW — `contracts/orchrole/orch-role.md:262-263`, the new text "bar the two lines below sent whatever it reads". The first bullet below that paragraph is "After a run lands, amend the board entries it superseded.", which is not a line, so "the two lines below" is ambiguous until you get past it. Naming the two lines (a motif run's Sketch line and an empty landing's line) would read without that hop. Evidence: `orch-role.md:270-277`.

No other twin is stale:
- Nothing refers to `KeptDescription`, `KeepDescription` or `kept/description.md` any more.
- The `beam.land_notice` comments in the beamsetting key, the dobbyengine config and the template still hold, since none of them named the kept copy.
- The `dobbyengine` doc, `hubevents` class docs, `LandNoticeState.Class` and `docs/overview.md:2275` agree with one another.

Tool calls:
1. grep for `land_notice` mentions and leftover kept-copy names across docs, contracts, pattern and internal: the fix's reach outside the files in context.
2. grep `docs/overview.md` and the orch role files for landing-notice and landing-line wording: twins of the changed sentences.
3. `sed` of `orch-role.md:134-144`: the routing line that grep surfaced, which was not in context.

No throwaway repository was created.
