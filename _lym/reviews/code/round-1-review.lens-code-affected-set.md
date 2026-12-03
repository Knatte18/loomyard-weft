```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: everything outside the changed lines that the diff's changes force.

## Affected set, per change

1. **doc.go shrinks from 804 to 99 lines, so its sections and statements are gone.** Everything that points into it:
   - `cmd/lym/uncontainedwrite_test.go:84`, the allowlist `Why`: **not covered** (F1).
   - `cmd/lym/destructiveguard_test.go:118`, the allowlist `Why`: **not covered** (F1).
   - `cmd/lym/destructiveguard_test.go:251`, the `//testtiming:keep` marker reason: covered, since doc.go:85 still names `TestMutationRecord_FabricengineProductionSource`.
   - `cmd/lym/destructiveguard_test.go:268`, `:292` and `:316`, the "mutation record section of fabricengine's package doc" messages: covered, since doc.go:78-85 keeps that section.
   - `docs/overview.md:143`, "two-sided design is documented in … package doc": covered, though thinly, by doc.go:1-6.
   - `docs/overview.md:282`, "suffix … package doc names it": covered by doc.go:4-5.
   - `docs/overview.md:624`, the rationale pointer: covered, because the diff drops it.
   - `tools/sandbox/SANDBOX-FABRIC-SUITE.md:1028`, "sole warp↔weft git-coordination module": covered by doc.go:1.
   - `internal/lymcwd/docslink_test.go:220`: a link fixture only, covered because the file still exists.
   - `pattern/PATTERN-lym-files.md:150`, the Windows-note pointer: covered, because the diff drops it. The note itself now lives nowhere (F2).
   - Other fabric packages (`fabriccore`, `fabriclayout`, `fabriccli`) and the comments inside the engine itself: no pointers into removed text.
2. **The `PATTERN-fabric-core` line and background lose "fabric's tests import no module above fabric".**
   - `pattern/PATTERN-fabric-boundary.md:165-172` still states the rule and names `TestFabricTests_ImportNothingAboveFabric`. Covered.
   - `TestEngineTests_StayWithinTheBuilderCallCap` is still named correctly in the background (line 86). Covered.
   - No test asserts the PATTERN line text. Covered.
3. **The `PATTERN-gitrepo-client-boundary` line and background gain "fabric parses no git output".**
   - The entry is cited in `cmd/lym/gitrepoboundary_test.go`, `cmd/lym/checkedcall_test.go`, `internal/fabricengine/remoterefslock_test.go`, `internal/gitrepo/{doc.go,noforceadd_test.go,gogitcaller_test.go,remote.go}` and `internal/gitexec/gitexec.go:15`. All cite it by name only, and none goes wrong. Covered.
   - The engine's other `gitexec` importers use only `gitexec.IsTransportFailure`: add.go:74, executor.go:209, originjudge.go:72 and others. So doc.go:40's "two files run git through gitexec themselves" holds. Covered.
4. **Declared PATTERN changes.** Both PATTERN.md lines in `001-root.diff` (lines 10 and 13) match the declared text word for word, and both backgrounds carry the change. Landed.
5. **Commit messages.**
   - The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers.
   - The record asks for no bug fix, so a `fix:` title with no `Root-Cause` is no finding.
   - "No code changes" holds: the stripped-code comparison showed only comment differences.
6. **Change description.** It claims the doc.go allowlist entries "stay accurate", which is false (F1). The line figures are out of date, but the handler already holds that.

## Findings

- **F1 — LOW, consistency, `cmd/lym/uncontainedwrite_test.go:84` and `cmd/lym/destructiveguard_test.go:118`.**
  - **Summary:** both allowlist entries for `internal/fabricengine/doc.go` justify themselves by doc.go's prose naming banned tokens. The new doc.go names none, so both reasons are now false and both entries are unneeded. `_lym/landing/summary.md:35` claims they "stay accurate".
  - **Evidence:**
    - Base doc.go named the tokens, at lines 413, 480 and 494 (`os.RemoveAll`, `os.WriteFile`, `createdToken{`, `createdBranchToken{`).
    - HEAD doc.go contains no token from `uncontainedWriteBannedTokens` (`uncontainedwrite_test.go:36-44`) and none from `destructiveGuardBannedTokens` (`destructiveguard_test.go:70-82`); the grep found only the plain prose at doc.go:57.
    - `scankit.Allowed` marks a hit on the file key alone (`scankit.go:246-255`), so `RequireNoStale` cannot catch this.
  - **Fix:** either remove both doc.go entries, or reword both reasons. Then correct the summary's "stay accurate" claim.
- **F2 — LOW, consistency, `pattern/PATTERN-lym-files.md:150` together with doc.go.**
  - **Summary:** the diff deletes the Windows verification note, which listed the platform branches never driven on Windows and what closing the gap takes. It also removes the one pointer to it. The record of the known gap now exists nowhere in the repository.
  - **Evidence:**
    - Base doc.go:703-718 held the note, and line 718 said "`internal/fslink` and `PATTERN-lym-files` currently assert the opposite".
    - `internal/fslink` has no equivalent note (grep for verification wording found nothing).
  - **Fix:** move the note to `pattern/PATTERN-lym-files.md`'s Windows bullet or to `internal/fslink`'s package doc, rather than dropping it.

Outside my lens, two doc.go accuracy problems for the handler to weigh:

- doc.go:36 claims the reader "is the package's one caller of `gitrepo.New`", but `bolt.go:160` also calls `gitrepo.New` (carried over from base doc.go:771 and bolt.go:177).
- doc.go:98 drops base line 340's contract that "a nil argument unsets its seam".

I created no throwaway repositories.

## Tool calls

1. Grepped the whole repository for pointers to the fabricengine package doc and for the dropped PATTERN rules: the manifest's grep covered only some directories.
2. Read the rest of that grep's saved output, past the preview, which was cut off.
3. Read the builder-cap test, `TestFabricTests_ImportNothingAboveFabric`, `PATTERN-fabric-boundary.md:160-175` and the citers of both PATTERN entries, to confirm the dropped rule still has a home.
4. Listed the `gitexec` importers, `gitrepo.New` callers, seam setters and lock-path users in fabricengine, to check the doc.go statements other text relies on.
5. Read the `gitexec` call forms, the base doc.go's matching statements and the setter signatures, to split old claims from new ones.
6. Read the base doc.go's Windows note and grepped `internal/fslink` for it, to find whether the removed note has a home elsewhere.
