```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines they touch.

**Per change, the set found:**

1. **`writeRecord` now writes through `fsx.AtomicWriteBytes`** (`internal/battenshed/seamchild.go:298-304`). The behaviour change is whole-or-nothing replacement, file mode 0600 instead of 0o644, and a `.tmp-*` file in the scratch directory after a kill.
   - Callers: `writeRunSettings` (`seamchild.go:231,234,241,255,258`) and the new child operation (`seamchild_linux_test.go:25`). Covered: the signature and the error contract are unchanged.
   - Readers of the records: only `readRecord` (`seamchild.go:280-293`), in the same process and as the same user. A search for the record suffixes and constant names finds no other reader in Go or markdown, so the mode change reaches no one. Covered.
   - Code that lists the scratch directory: `ClearRunMarkers` (`internal/battenshed/rownotice.go:39-60`) removes only names ending in `-row-notice` or the inner-run memory suffix. A `.tmp-*` name matches neither, so it is left alone and never tripped on. `HoldsFile` (`internal/shedrun/paths.go:494`) is called only on tracked run, kept and review directories, never on `ScratchDir`. Covered.
   - `MkdirAll` removed: `fsx.AtomicWriteBytes` makes the directory with 0o755 (`internal/fsx/fsx.go:53`), the same mode as before. Covered.
   - Doc comment on `writeRecord`: updated in the same diff. The `writeRunSettings` doc (`seamchild.go:153-162`) still holds. Covered.

2. **New `fsx` import in battenshed production code.** It is in `battenshedAllowedImports` (`seam_enforcement_test.go`). Covered.

3. **New test file that spawns its own test binary** (`seamchild_linux_test.go`).
   - Hermetic-env allowlist: `cmd/lym/hermeticenv_test.go` has its entry, with the same Why wording as the sibling fsizekit entries. Covered.
   - Tier rules (PATTERN-test-speed): the file calls `exec.Command` and opens its test with `tiergate.Require(t, 1)`, so it is not a tier0 file. Its `_linux` suffix matches the "one OS alone" rule. Covered.
   - Child dispatch in `TestMain` (PATTERN-test-isolation): `testmain_test.go` calls `fsizekit.ServeChild` before `tmuxkit.Main`. That matches the rule that a `TestMain` serving helper roles dispatches them before the entry point. The file-header comment is updated. Covered.
   - The fifth copy of `runUnderFileSizeLimit` against the Testkit rule (`pattern/PATTERN-test-isolation.md:200-202`, support used by two or more packages is never duplicated per package): the same file bars `os/exec` from every non-test file under `internal/testkit/` (`PATTERN-test-isolation.md:209`) and exempts only lymbin, tmuxkit and llmkit. So fsizekit cannot hold an `exec.Command` helper, and the per-package copy is forced. Not a finding.

4. **PATTERN-tolerant-records** (`pattern/PATTERN-tolerant-records.md:6`, a rewrite goes through `internal/state`): the record rewrite did not go through `internal/state` before this diff either. The answer key names `fsx.AtomicWriteBytes` explicitly, and the enforced part of the rule (no `DisallowUnknownFields`) holds. Not a finding: it was there before the diff and the answer key settles it.

5. **Declared PATTERN changes:** the directive declares none, so there is nothing to land.

6. **Commit message:** the `Root-Cause:` trailer names the truncating write in `writeRecord`, which is the defect the diff removes. The body's "a kill or a full disk" fits the EFBIG simulation fsizekit documents (`internal/testkit/fsizekit/fsizekit.go`, package doc). There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. Covered.

**Findings:** none.

Tool calls:
- One grep for every reader or doc of the record names, for `runUnderFileSizeLimit` or `fsizekit` in pattern files and docs, and for `.tmp-` or `AtomicWriteBytes` in pattern files. My context had readers only inside battenshed, not across the repository and its docs.

I created no throwaway repository.
