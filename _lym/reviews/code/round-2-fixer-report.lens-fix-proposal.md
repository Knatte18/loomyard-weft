```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F3; F1 and F2 were done differently, so they fall outside this lens).

**LOW: `internal/fabricengine/remove.go` `inspectPair`, the new own-branch test (`slices.Contains(names, warpBranch)`, else `own == "" && slugOfBranch(...) == slug`).** A pair standing on its own earlier-prefix branch now reads as foreign whenever any current pair name has a local code or records branch.

- **Case:** the pair stands on `old/<slug>`, never checked out elsewhere, the current prefix is `me/`, and a local `<slug>`, `me/<slug>` or matching `-weft` branch also exists, such as a leftover kept as unlanded.
- **Before the fix:** `slugOfBranch` returned `<slug>`, so `old/<slug>` was handled as the pair's own.
- **After the fix:** `firstLocalPairName` is non-empty, so `OwnBranch` becomes the leftover. `old/<slug>` is no longer deleted on origin (`RemovalJob` never does that for the checked-out branch once `OwnBranch` is set). The leftover instead goes to the own-branch deletes, local and, through the follow-up job, on origin, although this pair did not make it.
- **Limits:** the case needs two prefixes' branches of one slug to coexist, and the code delete still goes through the unlanded-work gate.
- **Evidence:** the new condition in `inspectPair`, `firstLocalPairName` in `pairbranch.go` (it counts a records branch alone), and the `removalOwnBranchActions` and `RemovalJob` comments in `fabriccore/removal.go`. Neither row of `AfterACheckoutOfAColleaguesBranch*` builds this state.

The other side of the same rule is a pair made under an earlier prefix, with no current pair name left, that is checked out onto `knut/<slug>`. It still reads the colleague's branch as its own. That is unchanged from before, and the new sentence in `_lym/landing/summary.md` ("A branch under another prefix still counts as the pair's own when no pair name of the slug is left locally") discloses it, so I do not count it as a finding.

Tool calls made: none.
