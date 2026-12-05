```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F2 proposals as carried out, through the fix-proposal lens.

**Finding 1, LOW.** `internal/areaengine/doc.go:33-34` now reads "…standard input, output and error, and the launcher's socket to its supervisor." The next line still says "The launcher's are `/dev/null`, and the attach client's are the operator's terminal." The antecedent of "The launcher's" is now the socket, so it reads as "the launcher's socket is `/dev/null`". The F2 proposal inserted a launcher noun between the sentence and its referent. Evidence: `doc.go:33-35`. Rewording line 34 to "The launcher's standard streams are `/dev/null`, and the attach client's are the operator's terminal." removes the ambiguity.

**F1 proposal.** I could not build a case where it is wrong.
- `spawnSupervisor` (`internal/areacli/start.go:259-262`) sets only `ExtraFiles = {released}`, and Go's `exec` does not close other inherited non-close-on-exec descriptors. The carried file (fd 5 in `lym area start`) therefore passes through to the supervisor as fd 5.
- The supervisor never closes inherited descriptors: `closeInheritedDescriptors` is called only from `Restrict` (`restrict_linux.go:52`), which the launcher and the attach client use.
- Line 499 runs `area stop` before the subtest, so `start` spawns a fresh supervisor. The positive control is therefore reachable.
- `EvalSymlinks` is applied only to the link comparison. The `err` it declares shadows nothing harmful.
- `errors` is added to the imports, and `go vet` passed.

**F2 proposal, `docs/overview.md`.** The sentence is consistent with the code and the doc.go change.

Unverified, as the review stated: the strengthened test still fails once `closeInheritedDescriptors` is removed. TestArea skips on this ABI 3 host, so neither the pass nor that failure was observed.

Throwaway repositories created: none.

Further tool calls:
1. Read `internal/areacli/start.go` lines 225-295, because my context lacked how `spawnSupervisor` passes descriptors to the supervisor.
2. Ran a grep for `closeInheritedDescriptors` and related calls, and for the `t.Run` and `area stop` lines of `area_test.go`, to see whether the supervisor closes inherited descriptors and whether the subtest starts a fresh supervisor.
