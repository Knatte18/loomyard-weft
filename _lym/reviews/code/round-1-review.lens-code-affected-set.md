```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what reads or describes it and checked whether the diff leaves any of it wrong.

**Per change, the set found:**

1. **`openToEveryUser` added, and `storeToolchain`'s new-copy and kept-copy paths call it** (`internal/farmserve/provision.go:550-588`).
   - `storeToolchain`'s own doc comment was updated in the diff: covered.
   - Package doc `internal/farmserve/doc.go:156-162`: the sent distribution's modes are added. The repair of a copy already kept is not described: not covered (finding 2).
   - Caller `provision` (`internal/farmserve/provision.go:440-445`): the refusal text names no cause of its own and wraps the error: covered.
   - Tests: `toolchainstore_test.go` keeps its table, and `toolchainmode_linux_test.go` is new: covered.
2. **`prepareInstallDirs` opens every kept distribution at a root-mode start** (`internal/farmserve/serve.go:428-454`).
   - Its doc comment was updated: covered.
   - Caller `serve.go:234`, which runs only outside the non-root mode: needs no change.
   - Package doc "Run user" section `internal/farmserve/doc.go:84-85`: it names only the toolchain directory as readable by every user, not the kept distributions or their repair at start: not covered (finding 2).
   - Test `rootprep_linux_test.go:81-100`: extended, covered.
3. **The change acts on the study `docs/research/farm-dotnet-live-trial.md`, whose fault 2 is "`dotnet` does not start".**
   - Report preamble at lines 3-11 and index entry `docs/research/README.md:240-243`: both still say "dotnet not starting on the farm [is] still open": not covered (finding 1).
4. **Rule documents.**
   - `PATTERN-research-preamble`: violated (finding 1).
   - `PATTERN-test-speed`, parallel rule: the new test skips `t.Parallel` and names the process umask in a comment at `toolchainmode_linux_test.go:22`: compliant.
   - `PATTERN-gate-farm`: its background says nothing of toolchain modes: no change needed.
   - `PATTERN-file-length`: `provision.go` is about 616 lines: compliant.
   - No declared PATTERN changes, and no stencils are touched.
5. **Commit messages.**
   - 0dd589c83 carries a `Root-Cause:` trailer naming the defect: the root directory alone was re-moded.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed, since the rootprep test's wanted map only grows.

**Findings:**

1. **BLOCKING · consistency** · `docs/research/farm-dotnet-live-trial.md:3-11` and `docs/research/README.md:240-243`
   - The change fixes the study's fault 2, but the report's yaml `outcome` and its index entry still say "dotnet not starting on the farm are still open".
   - `PATTERN-research-preamble` requires a change that acts on a study to update its preamble and index entry in the same change (`pattern/PATTERN-research-preamble.md` Rule, last bullet).
   - `status` may stay `open`, since the shared-build fault and the timing remain, but the outcome sentence on dotnet is now false.
   - Conflict to note: the parent's added entry drops "no update of docs/research/farm-dotnet-live-trial.md here". Its rationale is the timing figures. Under instruction 1, the constraint wins over that wording. Only the preamble and index outcome need a change; the body stays as it is.
   - Evidence: `docs/research/farm-dotnet-live-trial.md:8-10`, `docs/research/README.md:241-243`.
2. **LOW · consistency** · `internal/farmserve/doc.go:84-85` and `:156-163`
   - The package doc's "Run user" section says only the toolchain directory is readable by every user.
   - Its toolchain paragraph describes modes for a sent distribution only.
   - Neither says that a root-mode start, and a send of a version already kept, reopen a distribution kept with closed modes. That behaviour is now in `prepareInstallDirs` (`serve.go:447-452`) and in `storeToolchain`'s kept branch (`provision.go:556-557`).
   - Evidence: `internal/farmserve/doc.go:85`, `:160-163`.

No throwaway repositories were created.

Tool calls:
- Grepped docs, PATTERN and `doc.go` for statements about toolchain modes and the umask. The manifest held only the diff's `doc.go` hunk, not its other sections or the repository docs.
- Read the research report's preamble, its index entry, `doc.go:80-90` and the `PATTERN-research-preamble` background. The manifest did not cover the study the change acts on.
