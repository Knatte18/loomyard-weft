```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. I checked each refusal, stop and recovery step the cards add, and whether the next step each one names can succeed.

**Findings**

1. **MEDIUM — Card 6, the seam refusal. The refusal has callers the card does not name, and the way forward those callers give cannot succeed.**
   - Card 6 re-signs `internal/fabricengine#withoutFinalizeEntered` to return an error, and says `replayWeft` and `replayBolt` are "its only callers".
   - There is a third direct caller: `internal/fabricengine/originreconcilemoves.go:607` (`return withoutFinalizeEntered(l, ended), nil`).
   - The new error also reaches `replayWeft` and `replayBolt` through paths the card does not cover:
     - the rejected-push retries, at `internal/fabricengine/pushclassified.go:1092` (`replayWeft`) and `pushclassified.go:1189` (`replayBolt`, reached from `retryBoltPush`);
     - the origin reconcile's moves, at `originreconcilemoves.go:257` and `:259`.
   - On the push path, `pushClassified` would record the unset-seam refusal as a failed push of class `other` and mail orch. The next step that record names is re-running the push or `lym board sync`, and that cannot succeed while the seam stays unset. The refusal's own way forward, the hubforge install, is lost in the record.
   - Fix: list these callers on card 6. Say what each path does with the refusal: return it unrecorded, as the pull does, or refuse the push up front, the way a push with machine names already refuses a missing codec.

2. **LOW — Card 5 and card 4, the rewind. A corrupt previous-transition status gets a different error text, despite card 5's "keeps every error text".**
   - Today `statusAtCommit` parses the status before any write and fails with `parse the status of %q at %s: %w` (`codetipsettle.go`, `statusAtCommit`).
   - Card 4 moves the parse into `StatusCodec.Rewind`, which returns its error unwrapped.
   - Card 5 wraps every rewind error as `write the status of %q as the previous transition left it: %w`.
   - So the same bad record now reports a write failure without the commit SHA. That is a D5 wording change, and the way forward is less precise: the operator no longer learns which transition's record is corrupt.
   - Fix: have the seam-call runner tell a parse failure from a write failure, for example with a codec parse step before the write, and keep today's `parse ... at <sha>` text.

3. **LOW — Card 5, step 1. Moving the seam refusal first changes which refusal is reached first.**
   - Today the namespace refusal is reached before anything else.
   - Card 5 still claims `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs`'s row "alone pins the namespace refusal before the fetch". That claim still holds on a hubforge hub, because its seams are installed.
   - On a process with a seam unset and a broken namespace, the operator gets the seam way forward first. Following it leads to the namespace refusal next, so the sequence still progresses.
   - No change is needed beyond the card stating the new order. It is noted because the card says the flow keeps today's behaviour.

**Every other refusal, stop and recovery, and whether its next step progresses**
- Card 5 `CodeTipSettleRule`: the unsupplied-seam refusal names the hubforge install, which progresses. The "names no code tip" and "holds no status record" stops are today's texts, unchanged, and leave nothing written. A failed rewind ends the list before the commit, as today, and leaves the state consistent.
- Card 5 `UpstreamRunUnfinished`: the seam refusal progresses, and the `parse` text around the codec error is kept.
- Card 6 `weftEndedByOrigin`: the refusal comes before the replay locks and is returned as a weft infrastructure failure. The seam way forward progresses.
- Card 8 `ErrWarpDirty`, `ErrWarpRewound`, `ErrWarpDivergedUnpushed`, `ErrNoSurvivingAnchor`, the weft dirty stop and the conflict stop: their texts and way forwards are unchanged and still lead somewhere.
- Card 9 `fetch_failed`, `dirty` and `diverged` skips: the details are kept byte for byte, and their re-run or `lym board sync` steps progress.
- Card 10 `FastForwardPair` refusals: `FastForwardMergeInProgress`, `FastForwardDirty` and `FastForwardNotFastForward` move nothing and return a nil error, and their callers word them, as today. A failed reset returns its error after `destroy.go`'s guard, as today.
- Cards 3, 11 and 12 add no refusal. `StencilBaseByStamp`'s not-found answer is unchanged.

**Tool calls**
1. A grep for the callers of `replayBolt`, `replayWeft` and `withoutFinalizeEntered`, plus a read of `pushclassified.go:1120-1175`. My context lacked the full caller set of the function card 6 re-signs, and the push retry's handling of a replay error.
