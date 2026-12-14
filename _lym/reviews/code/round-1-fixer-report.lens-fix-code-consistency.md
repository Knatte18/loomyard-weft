```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the change set for agreement with its surroundings and for missed set members. Sets left unchecked: none. The F6, F16, F5, F8, F14 and F12 searches turned up no member the fix missed. The hand-written reports left in `webstercli/smoke_test.go` and `verbs_test.go` are outside F9's "new tests".

**LOW:** `written` in `HostResetOwnBranch` (`internal/fabricengine/hostreset.go`) and in `fetchHostParent` (`internal/fabricengine/hostmerge.go`) do not include `refs/remotes/origin`.
The fix added `refs/remotes/origin/<name>` to `ResetMoving`'s `linkable` so that a linked refs directory refuses. On the reset path, though, `remoteOnlyCommitsOf` fetches before `ResetMoving` runs, so the fetch would already have written through a linked `refs` or `refs/remotes/origin` directory. Both lists check only `logs/refs/remotes/origin` and the lock files. F2 did not name these two sites.

**LOW:** the `HostMergeIn` doc comment (`internal/fabricengine/hostmerge.go`) does not mention the new refusal.
`readDirty` now refuses a HEAD that does not resolve to the own branch's tip. The comment still describes only the parent fetch and the conflict state, while the `HostMergeContinue` and `HostMergeAbort` comments list their refusals.

No throwaway repository created.

Tool calls, each a search my context did not already hold:
- grep of `fabricengine`, `fabriccore` and `fabriccli` for merge-state and HEAD literals, to find other parse or literal sites (F6, F16).
- grep of test files for policy, transcript and report literals, to find remaining copies (F8, F9).
- grep of code, docs and patterns for `InstallBrokerDial`, `brokeredRunner` and the old reset message, to find stale references (F5, F10).
- grep of docs and `gitrepo` for the lock-transfer and linked-file wording, to check twins (F14).
- grep for callers of the changed symbols.
- grep for non-test references to `forEachTranscriptLine`, then one for the other `MergeTree` users (F12), as two calls.
