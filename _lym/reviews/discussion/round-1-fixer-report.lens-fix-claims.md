```yaml
lens: fix-claims
outcome: reported
```

Fix-claims lens: checked every claim the fix added or rewrote in the decision record against the code at HEAD.

**LOW: the F8 Constraints bullet credits the wrong function.**
- Changed text: "and the push round's `pushedRefLines` reads an arrowless deleted line as success."
- Summary: `pushedRefLines` does not read that line as success; it drops it. The success comes from `pushBatch`, which counts a ref it cannot find among the lines as a success.
- Evidence:
  - `internal/gitrepo/pushround.go:306-309`: the line is skipped because `strings.Cut(line, " -&gt; ")` finds no arrow.
  - `internal/gitrepo/pushround.go` in `pushBatch`: the `case !shown || !strings.HasPrefix(line, "!"):` branch leaves that ref's outcome nil.
- What is true: when the lines include an arrowed refusal of another ref, an arrowless deleted ref is answered as success. That is the case in the stated push, so the design holds and only the attribution is wrong.

Claims that hold:
- **D2 empty owner:** a prime with no recorded root owner reads as not owned elsewhere. `internal/beamcli/dobbydeps.go:491-506` gives an empty owner, and `boardengine.OwnedElsewhere` returns false when the owner is empty.
- **D3 branch prefix:** `branch_prefix` is a machine key that may change while pairs are live. Evidence is `internal/fabricengine/config.go:142` and line 1 of `template.yaml`.
- **D5 lock keep:** the removal compacts at `SeamPairHandOver` before `finishTeardownHold`, under the held lock (`runners.go:666-689`). Both `finish` methods write the pending record (`remoteteardown.go:459`, `:485`). The pending-record write failure is only logged (`remoteteardown.go:485-487`). `pendingTeardowns` probes the lock with a shared try-lock (`pendingteardown.go:128-136`).
- **D5 unread origin:** today's rule keeps every local tag when origin is unread (`housekeeping.go:203-207`).
- **D5 clone check:** `countCommitsOriginLacks` and `tagsOriginLacksByTree` count local tags that origin lacks (`clone.go:670-714`).
- **Notes:** `RecordsArchiveTags` fails the whole listing on one failed fetch or log, and it lists local tags as well as origin's (`snapshotrecords.go:224-272`).

Tool calls:
1. Read `pushedRefLines` and the call sites of `writePendingTeardown` and `finish`, because my context held only the `pushBatch` switch and one of the two pending-record writers.

No throwaway repositories created.
