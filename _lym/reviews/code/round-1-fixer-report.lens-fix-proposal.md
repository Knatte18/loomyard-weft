```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer applied as written (F1–F9).

**Findings**

- **LOW. `PATTERN.md`, `PATTERN-test-stand-ins` line (F4), now marked `(test)`.** The new marker sits against that entry's own background, whose `## Enforcement` section still reads in full: "Review discipline; no test scans for a stand-in."
  - A reader following the marker finds the background saying review alone holds the entry.
  - `internal/pattern/doc.go` says that on a cluster entry the marker means "at least one member rule is test-enforced, and the cluster's background file marks each member rule that is review-only".
  - The background does name contract tests for individual stand-ins, so the marker can be defended. The `Enforcement` sentence then needs to say what those tests hold and what is left to review. The other choice is to leave this one entry unmarked.

No case found against the proposals for F1, F2, F3, F5, F6, F7, F8 and F9. I did not check F2's restored introduction rules against the peer code; they are the base text's wording.

**Calls made (no throwaway repositories created)**

- `git show 3410eeaf0:pattern/PATTERN-test-speed.md`, to check F8's "a whole gate does" against the base text, which my context did not hold. It matches.
- One call reading `pattern/PATTERN-test-stand-ins.md` lines 115–135 and `internal/pattern/doc.go` lines 58–75, and searching for `.Remove(` calls and in the uncontained-write guard. My context held only grep hits for the first two and nothing on the other removals, which F5's Bound depends on.
