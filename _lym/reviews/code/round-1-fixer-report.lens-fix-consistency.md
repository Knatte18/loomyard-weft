```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 change set.

1. **MEDIUM** — `internal/fabricengine/doc.go`, `# Required seams` (F12 rewrite): "The push, the origin reads and the origin reconcile reach run records, run locks and status records only through seams" is still false.
   - A rejected records push decodes shed status directly: `retryWeftPush` (`pushclassified.go`) → `takeoverStop` / `primePushTakeovers` → `ReadUpstreamTakeover` (`takeover.go:90-112`) → `originStatusAtTip` (`handover.go`) → `shedengine.ParseStatusTolerant`, with no codec seam.
   - `OriginParentRunStatus` and `OriginBattenStatus` are origin reads that decode the same way.
   - The review's own issue text names `takeover.go` and `handover.go` as the remaining decoders, so the sentence needs to exclude the takeover read and name which origin reads it means.

2. **LOW** — `internal/fabriccore/pushside.go` `judgePushOrigin` (F1) against `internal/fabriccore/action.go`.
   - The rule now emits `Action{Kind: ActionRefDelete, Store: …}` with no `Ref`.
   - The sibling kind comment still says `ActionRefDelete deletes a ref: Store, Origin, Ref and Expect`, under "Each kind's comment names the fields of an action that the kind reads".
   - A reader would expect this action to name its ref. The comment should say that the push's tracking-ref delete takes the job's branch and names none.

3. **LOW** — `internal/fabricengine/pushclasses_integration_test.go`, the doc comment of `TestPushFailureClasses` (F5).
   - It says each row "reads the failed-push record, the mail and the origin it leaves".
   - The rewritten `ARejectionThatOutlastsTheBackoff…` and `APushToAnUnreachableOriginWritesATransportRecordAfterTheBackoff` rows read neither the mail nor the origin tip.

Tool calls (3):
- grep for old log messages, deleted test names and old doc and error wording across `.go`, `.md` and `.yaml`: my context did not show repo-wide references.
- read `fabriccore/action.go` and the head of `requiredseams.go`, and grep `docs/logging-inventory.md` and the ref-delete uses: the action kind comments were not in context. The logging inventory holds no stale push message.
- grep `takeover*.go` for the status decode path: my context showed only one line of `takeover.go`.
