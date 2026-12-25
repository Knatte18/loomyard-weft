```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed (F1, F2, F3, F5, F7); F4 and F6 were changed beyond the proposal and are left out.

**1. MEDIUM: F5, `pattern/PATTERN-single-repo-hub.md`, "A one-repository hub adds two lifecycle branches" and the Rule line's `differing only by`**
- The proposed count is still wrong: cleanup has another layout branch.
- `fabricengine.PlainArchiveTagsOnOrigin` (`internal/fabricengine/cleanupremotewarp.go:298-308`) returns early for the identity namespace. Only a one-repository hub lists the archive tags under origin's plain `refs/tags/`, with the commands that move them.
- `lym fabric cleanup` calls it (`internal/fabriccli/cleanup.go:63`), so the text states a bound the code does not hold, and "Everything else is shared" is false with it.
- Either name this listing as well, or drop the count and word the list without claiming it is complete.
- Board reflog expiry also branches on the layout (`housekeeping.go:535`), but it is not one of the verbs the Rule lists.

**2. MEDIUM: F1, `internal/cliwire/doc.go:25`, "internal/hubgeom and internal/standalonegeom build the Geometry of a run from them."**
- "Them" is the told strings `cliwire` returns, and `hubgeom` builds nothing from those.
- In hub mode, `burlercli/wiring.go:125-152` calls `hubgeom.ReedGeometry(loc)`, `PauseGeometry(loc)` and `BurlerGeometry(loc)` on a `Location`, not on `cliwire`'s strings. Only the standalone path (`ResolveStandalone`, line 169) hands `cliwire`'s results on to a Geometry builder.
- A sentence that holds: "`internal/standalonegeom` builds the Geometry of a standalone run from them." The alternative is to delete the second half of the sentence.

No finding on F2, F3 or F7.

Tool calls (no throwaway repository created):
- A grep for layout branches, `cliwire`/`hubgeom` use and `Getwd`/`hubAccountLetters`: the context had only the review's named sites.
- A grep with context around the namespace comparisons: those function bodies were not in context.
- A grep for `PlainArchiveTagsOnOrigin` callers: needed to tell whether it belongs to a lifecycle verb.
