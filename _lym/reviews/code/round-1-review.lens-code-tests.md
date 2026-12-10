```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: map each critical behaviour the diff adds to the test that pins it, and flag narrow tests one broad test could hold.

**Per critical behaviour, the test that pins it**

- A fabric commit that adds a secret file is refused on the warp side and on the weft side, and lands nothing: `TestCommit_SecretPath_RefusedAndCommitsNothing` (`internal/fabricengine/commit_integration_test.go:424`).
- A fabric commit never refuses a tracked file, because only untracked or staged-as-added paths count: `TestCommitAndReadPrimitives`, step "NewPathsIn lists the untracked and staged-added paths…" (`internal/gitrepo/gitrepo_test.go:~387`). It covers the tracked edit, the ignored file and the pathspec scoping.
- `AddedFilesBetween` lists only the paths head's tree adds, never a modification or a deletion: `TestCommitAndReadPrimitives`, step "AddedFilesBetween lists only the paths head's tree adds" (`internal/gitrepo/gitrepo_test.go:~343`).
- `record-batch` fails a batch whose commits add a secret file, for a shipped pattern and a hub pattern, and records a batch with none: `TestRecordBatch_SecretFileFailsBatch` (`internal/websterengine/recordbatch_test.go:1455`). It drives the fake `AddedPaths`; the thin `addedPaths` wrapper rests on the gitrepo test above.
- A hub's patterns merge with the shipped list and never lift a shipped one: `TestLoadSecretPathMatcher`, row `ShippedPatternStillApplies`, and `TestMatcher_Match`, row `ShippedPatternWinsOverAdded`.
- A malformed hub pattern surfaces as an error instead of being skipped: `TestNew_RefusesMalformedPattern`, and `TestLoadSecretPathMatcher`, row `MalformedPattern` (`ErrInvalid` naming the key).
- The local layer cannot set `secret_paths`: `TestLoadConfig`, the new `secret_paths` row (`internal/fabricengine/config_test.go:117`).
- The shipped list matches its named patterns at any depth, and look-alike names pass: `TestMatcher_Match`.
- The hub's `fabric.yaml` `secret_paths` reaches `record-batch` through `webstercli`'s `wireHub` → `c.secretPaths` → `RecordDeps.SecretPaths`: **none**.

**Findings**

1. **MEDIUM · design · `internal/webstercli/wiring.go:230`**
   - Summary: no test catches a break in the hub wiring that hands `fabric.yaml`'s `secret_paths` matcher to `record-batch`. If the wiring is dropped or loads the wrong dirs, webster silently checks the shipped patterns alone, and a hub-declared secret file lands in the branch.
   - Evidence: `internal/webstercli/wiring.go:230-232` and `internal/webstercli/recordbatch.go:114-120`. A grep finds `secretPaths`, `secret_paths` and `SecretPath` only in the non-test files `wiring.go`, `recordbatch.go` and `cli.go`, and in no `webstercli` or `cmd/lym` test. `TestRecordBatch_SecretFileFailsBatch` sets `fx.Deps.SecretPaths` directly, past the CLI.
   - Fix: add a row to an existing `webstercli` record-batch flow test, for example the hub-wired one in `verbs_test.go`. It writes `secret_paths: "*.key"` to the hub's `fabric.yaml`, has the fake git report `tls/server.key` added, and asserts the batch fails naming `*.key`.
2. **LOW · consistency · `internal/fabricengine/config_test.go:291-294`**
   - Summary: the matching rows of `TestLoadSecretPathMatcher` repeat `TestMatcher_Match`. `AddedBaseNamePattern` is the same input and want (`*.key`, `tls/server.key`). `AddedSlashPattern` repeats `AddedSlashPatternMatchesWholePath`, and `ShippedPatternStillApplies` repeats `EnvInSubdirectory` and `ShippedPatternWinsOverAdded`.
   - Evidence: `internal/fabricengine/config_test.go:291-294` against `internal/secretpath/secretpath_test.go:143-156`.
   - Fix: the config test's own behaviour is that `secret_paths` is read from the hub file, split on whitespace, and kept beside the shipped list. Keep one row over a two-pattern value that asserts one added hit and one shipped hit, plus `MalformedPattern`, and drop the rest.
3. **LOW · consistency · `internal/secretpath/secretpath_test.go:173-197`**
   - Summary: `TestNew_RefusesMalformedPattern` and `TestHits_DescribeNamesEachPathAndPattern` are narrow tests that `TestMatcher_Match` could hold. A malformed pattern fits as a want-error row of that table. The `<path> (pattern <p>)` rendering is already asserted through the public refusals: `TestCommit_SecretPath_RefusedAndCommitsNothing` asserts `id_rsa (pattern id_rsa)`, and `TestRecordBatch_SecretFileFailsBatch` asserts `config/.env (pattern .env)`.
   - Evidence: `internal/secretpath/secretpath_test.go:173-197`, `internal/fabricengine/commit_integration_test.go:~459` and `internal/websterengine/recordbatch_test.go:208`.
   - Fix: fold the malformed case into `TestMatcher_Match` as an error row. Fold the `Hits` ordering and `", "` join into one row of the same file, or drop it given the two refusal tests.

**Tool calls**

1. A grep of `internal/webstercli` and `cmd/lym` for secret-path wiring tests, and of `newRecordFixture` for process-global state. The manifest held no `webstercli` test file and not the fixture body.

I created no throwaway repositories.
