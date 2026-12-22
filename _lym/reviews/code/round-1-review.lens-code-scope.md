```yaml
lens: code-scope
outcome: reported
```

Lens `code-scope`: tracing the diff's changes to D1–D11 and the record's "Added after Discussion" entries.

**Per change**

| Change | Traces to |
|---|---|
| Before figures (card 1) | D8 |
| `internal/landingcore`, the Finalize, queue, gate/fixer, owner, PR and guard/align moves (cards 2–7), `stopEnding` | D2 |
| Leaf section, leaf test, `testmain` | D10 |
| `overview.md` rows, ratchet entry, import allowlist, `landingshed/doc.go` | forced by D2 |
| `prmerge.go`, `finalize_fixer.go`, moves of `pushParent` and `syncParent` | D2 (relocation within its cards) |
| `landingshed` rig and local-landing flow | D5, D6 |
| `fabriccore` lone tests folded into tables | D1 |
| Ownership, host git, engine rules, anchor/remove moves, engine cap and doc | D3, D7 |
| `fabriccli` rig, pair-life flow, anchor steps | D5, D6 |
| `pairteardown/rules.go`, method rewiring, `busy.go` move | D3 |
| `pairteardown` rig and ended-pair flow | D5, D6 |
| `gitrepo/pushrules.go` and its rows | D3, F3 entry |
| `gitrepo` rig and five flows | D5, D6, D1 |
| Redundancy section | D9, F9 and F11 entries |
| Test cuts, four builder caps, `doc.go` paragraphs, inventory rows | D7, D4, D5, D11 |
| Research preamble and README, `PATTERN-single-repo-hub` holder, `followup.go` and `teardown.go` comments | forced by the cuts |
| After figures | D8 |
| Format and `fix` commits | forced |

I found no unrequested scope.

**Per decision**

| Decision | Built by |
|---|---|
| D1 | cards 2–23. The cut is small in several packages, which the D4/D7 keep rule and the 2026-12-22 entries defer. |
| D2 | cards 2–7 |
| D3 | cards 10–13, 15, 17 |
| D4 | partly, in cards 20–22. Stand-ins that kept tests still use stay under D7, and the 2026-12-22 entry holds that for this run. |
| D5 | cards 8, 14, 16, 18, 23 |
| D6 | cards 8, 14, 16, 18 |
| D7 | cards 20–23 |
| D8 | cards 1, 24 (the change description is not written yet) |
| D9 | card 19 |
| D10 | card 2 |
| D11 | cards 17, 20–22 |
| F3 entry | card 17 |
| F9 and F11 entries | card 19 |
| F10 entry | the figures file's `## Deleted tests` |
| Card 21 entry | card 21, except the naming gap in the finding below |
| Second-cut entry and its withdrawal | withdrawn, so nothing to build |

**Finding**

1. **LOW, `scope`, `docs/benchmarks/test-cut-landing-fabric.md:68-115`.** The card 21 entry's naming requirement is not met for `landingshed` tests it names as kept.
   - The entry says card 20 keeps "the autorun_test.go, TestParentMergeTip and finalize_landingrecord_test.go tests", and that "Each kept test is named in the figures file's Deleted tests part as kept, with its reason."
   - The `### landingshed` part names `TestParentMergeTip`. It does not name `TestFinalize_AutorunFiles` (`internal/landingshed/autorun_test.go:43`), `TestFinalize_LymDirsOutsideTheAnchor` (`autorun_test.go:157`) or `TestFinalize_LandingRecordAndIndexRow` (`internal/landingshed/finalize_landingrecord_test.go:119`).
   - Evidence: `_lym/discussion/decision-record.md:273`, and the figures file's full diff.

**Outside my lens:** card 17 asks for the lines between the keep-newer block's close and the last `runChecked` in `moveTrackingRef` to stay byte for byte so `7fb00112a` merges. The diff deletes that block right at the insertion point (`internal/gitrepo/pushdestination.go`), so check it under focus item 5.

**Tool calls**
1. `cat` of the decision record: my context held only a summary of it.
2. Read of the saved output of that `cat`: the output was too large to show inline.
3. `grep` for builders outside the rigs, the test names in `autorun_test.go` and `finalize_landingrecord_test.go`, and `git show --stat 204ff54cc`: the manifest had none of these.

No throwaway repository was created.
