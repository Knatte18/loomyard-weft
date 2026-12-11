```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through it.

**Cases run**
- `tentedHalt`, with `Deps.Tented` nil, returning false, and returning true: nil reads as outside a tent. True gives `landingHalt` with kind `HaltTented` and a reason that opens with `LandingStopPrefix` and has a `way forward:` clause. `HaltTented.Transient()` is false (handback.go:95), so no driver re-runs it. Correct.
- `landingForDecision`, closed PR, review ended, not MergeAtOnce, tented: reads Status, then halts before `Reopen`. Correct.
- The same with MergeAtOnce: it returns a `reopen` landing, and `mergeOnGitHub` halts before the push and before the reopen at :563. Correct.
- `landingForDecision`, no record, MergeAtOnce (`open: true`): `openAtOnce` sits after `tentedHalt` in `mergeOnGitHub`, so nothing is opened. Correct.
- `pullRequestLanding`, beam with no PR recorded, run record open: it returns a merge landing and the halt comes in `mergeOnGitHub`. Correct.
- `recordedBeamLanding`, open and merged cases: open halts in `mergeOnGitHub`. Merged lands locally and only drops the beam record. Correct.
- Already-merged PR (`prLanding{atOnce}`): local landing, no GitHub write, no halt. Correct.
- `dropRecordedPullRequest`, tented, record shows a PR that is already closed: it halts and keeps the record. No GitHub write would have happened, but `removePRRecord` commits and pushes the record through the `CommitRecord` seam, so halting is the safe choice. Correct.
- Halt in `mergeOnGitHub`: `landUnderLock`'s defer releases the parent lock. The queue entry is untouched, because `actOnOutcome` runs only for non-merge landings. The host-shell step reruns Finalize. Correct.
- `mergeOnGitHub` is reached only after `mergeAndGate`, `commitParentRecords` and `recheckLock`. A tented landing therefore runs the whole gate, and possibly a fixer session, under the parent lock before it halts (finalize.go:677-708). See finding 2.
- `intakeClose`, tented, payload `{"issue":27,"reason":"Noise."}`: number and reason are checked, then the refusal comes, with payload `{"completed":false,"issue":27,"reason":"Noise."}`. No GitHub read or write, no board write. Correct for a caller that is not the intake strand.
- `intakeClose`, tented intake strand, issue not in its listing: the tented refusal comes before `checkListed`. See finding 1.
- `intakeImport`, tented: listing check, GitHub read, verdicts written, board written, then `ErrFields` with `close`, and no `CommentAndClose`. An already-imported issue prints `recorded` with no payload, the same as before the diff. Correct.
- `tentedCloseRefusal`, reason holding `&lt;`, `&amp;` or a newline: `json.Marshal` escapes them as `<` and `\n`, which still decode to the same reason. The marshal cannot fail. Correct.
- `runCreate`, tented: refuses before reading the body and before any transport call. Unmarked: unchanged. Correct.
- `dropTransportKeysFromConfigEnvList`, keys `URL.x`, `Protocol.y`, `urlfoo.z`, count unset or `abc`: the first two are dropped case-insensitively, `urlfoo.z` is kept and renumbered, and a missing or non-numeric count is left as it is. Correct.
- `loadDocPolicy`, block with no closing fence, with two yaml blocks, or with a mark left unfilled: each case calls `Fatalf`. Correct.
- `TestAnthropicRouteBodyGuard`: the client transport has no Proxy, so it ignores `HTTPS_PROXY`. The 502 rows show that the 403 rows come from the body guard and not from a blanket refusal. Correct.
- `TestFinalize_PullRequest` tented rows: the expected calls fit the code paths above, for example the mode-off row stops after `RequiresPullRequest` and before Status. Correct.

**Findings**

1. LOW, design, `internal/boardcli/intake.go:537` (the `caller.tented` check in `intakeClose`). A tented intake strand that names an issue outside its listing gets the tented refusal, with a ready-made `close` payload, where it should get the listing refusal. The stencil then has the operator run that payload from a host shell, so the listing guard is bypassed. `intakeImport` checks the listing first (intake.go:458-462), and `checkListed` reads only the local intake record. The fix is to put the tented refusal after `checkListed`, which still comes before any GitHub call.

2. LOW, design, `internal/landingshed/finalize_pr.go:552` and `finalize.go:677-708`. A tented landing through GitHub halts only inside `mergeOnGitHub`. That comes after `mergeAndGate` has run the full landing gate, and possibly a fixer, inside the tent while holding the parent lock, so other runs' landings wait on gate work the halt throws away. `needsGitHubOnDisk` (finalize_pr.go:266), or the `landing.merge` decision at finalize.go:583, could halt before the gate.

**Tool calls**
- Read handback.go `Transient`, stuck.go `landingHalt` and intake.go:440-500 (`intakeImport`'s order of checks before the close). My context held the diff hunks but not these definitions or the import's listing order.

Created no throwaway repositories.
