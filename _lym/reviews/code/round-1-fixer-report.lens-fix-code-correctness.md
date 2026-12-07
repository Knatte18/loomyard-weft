```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the change set (F1–F5, F9–F16 fixes).

I found no broken caller and no wrong result on the main paths. `PushRescue`'s only callers pass the new slug, the second pause read is covered by the new `run_test` row, and the way forward built from the branches matches what `ClassifyEntries` puts on the entry (it appends no suffix).

1. **MEDIUM** — `internal/loomcli/prepush.go` `pushPastStop`, the failed-rescue alarm.
   - A transient rescue failure now notifies the orch. This includes a teardown lock held by a removal (`PushRescue` returns `ErrPairPushRunning`) and a one-off transport error on the rescue push.
   - This contradicts `pattern/PATTERN-pair-remote.md`, which says: "An owed push, on an unreachable origin or a held teardown lock, is retried in the pusher with no record and no notice."
   - The same file's new line, "a rescue that fails alarms once per divergence", states no exception to it.
   - The transient failure also uses up the divergence's one key, so a later lasting refusal posts nothing new.

2. **LOW** — `internal/loomcli/prepush.go`, the dedup key `verdict.reason+verdict.originHeads`.
   - For a `gone` branch `OriginHead` is empty, and an ended entry sets no `originHeads`.
   - The scratch file is never cleared. A second divergence of the same shape, after the first was settled, therefore has the same key.
   - If its rescue fails, nothing is posted, although the docs say "once per divergence".

Calls:
- grep of `origintypes.go`, `originended.go` and `originjudge.go` for the way-forward assembly: my context did not show how `entry.WayForward` is built.
- `sed -n 170,217p internal/fabriccore/originjudge.go`: needed the body of `ClassifyEntries` to confirm that no suffix is appended.

I created no throwaway repositories.
