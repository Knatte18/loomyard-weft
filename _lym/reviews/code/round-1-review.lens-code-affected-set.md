```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I looked for every caller, test, doc and rule document that reads it.

**Affected set per change**

- **go.mod / go.sum, tenter v0.10.0 → v0.11.0.** No other file in the repo pins the tenter version. go.sum has both v0.11.0 lines. The module cache diff shows the only code change is the namespaces probe in `cli/namespace_linux.go`, plus `Version`. Covered.
- **`StartThroughReplacement` and `replacedBinaryStarts` removed (`internal/tenting/missinglayer.go`).**
  - Callers: `internal/tenting/tenting.go` `runCheck` and `internal/gitexec/runner.go` `startOnce`. Both are rewritten in the diff. Covered.
  - Tests: none referenced it at HEAD, and the diff deletes no test file. Covered.
  - File header and the `tenting.go` package-doc line: both updated. Covered.
  - `pattern/PATTERN-tent-git-writes.md:107-108` still says a refusal whose lym binary was replaced during the start is tried again, and that tenter cannot mount a replaced binary by its name. **Not covered** (finding 1).
- **`runCheckOnce` folded back into `runCheck` (`internal/tenting/tenting.go`).** The doc comment's retry sentence is removed. No other caller. Covered.
- **`gitexec.Runner.startOnce` makes one start.** Its doc line is removed. The only caller is `start` (`runner.go:169`), whose spawn-again loop is unaffected. `HostGit`'s type doc (`internal/fabricengine/hostgit.go:84-89`) never described the replaced-binary restart. Covered.
- **Missing-layer refusal moves from the broad host git test to `TestHostGitStartRefusal`.**
  - Production callers of `HostGitStartRefusal`: `internal/fabricengine/hostgit.go:219,291`. Unchanged. Covered.
  - Reader of `ErrHostGitNotApproved`: `internal/shuttleengine/tenterreach.go:189`. Unchanged. Covered.
  - The "Held by" list in `pattern/PATTERN-tent-git-writes.md:118-121` still names the broad test, which no longer asserts the missing-layer refusal, and does not name `TestHostGitStartRefusal`. **Not covered** (part of finding 1).
  - The way-forward text in `HostGitStartRefusal` (`internal/tenting/hostgit.go:162`) says to run the same command again. **Partly stale** (finding 2).
- **Broad test subtest renamed and flipped (`internal/fabricengine/broadhostgit_linux_test.go`).** The file header and the inline comment are updated. The test name in the PATTERN "Held by" list is the top-level test, which is unchanged. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Commit messages.** Commit ee1e381 explains why the restart code was dropped despite the record's go.mod/go.sum-only decision. No `Pattern-Departure:` trailer is used, and the change contradicts no PATTERN entry's rule line, so none is needed.

**Findings**

1. **MEDIUM, consistency.** `pattern/PATTERN-tent-git-writes.md:107-108` and `:118-121`.
   - The background still says a refusal whose lym binary was replaced on disk is tried again because tenter cannot mount a replaced binary. The diff removes that retry and its cause: `StartThroughReplacement` is gone from `missinglayer.go`, and `runCheck` and `startOnce` now start tenter once.
   - Its "Held by" list does not name `TestHostGitStartRefusal` (`internal/tenting/hostgit_test.go:151`). That test now holds the bullet at `:105-106` that a missing layer is named and never called missing or not approved.
   - Fix: delete the two retry sentences and add `TestHostGitStartRefusal` to the "Held by" list.
   - Evidence: `pattern/PATTERN-tent-git-writes.md:105-109,118-121`; diff piece 004 (`missinglayer.go`, `tenting.go`); diff piece 003 (`runner.go`).
2. **LOW, consistency.** `internal/tenting/hostgit.go:162`.
   - The missing-layer refusal's way forward opens with "run the same command again, and if it is refused again, make the machine enforce the layer as before". A retry fixed the binary-replaced-during-install race, and v0.11.0 removes that cause.
   - Fix: the way forward should name the machine's repair and the approve-line diagnosis first. Keep "run again" only if another transient cause still applies.
   - Evidence: `internal/tenting/hostgit.go:152-166`; the module cache diff of `cli/namespace_linux.go` between v0.10.0 and v0.11.0.

Tool calls:
1. Grepped docs, patterns and Go files for stale tenter version pins and replaced-binary or missing-layer wording. The manifest held no doc or pattern search.
2. Read `pattern/PATTERN-tent-git-writes.md:95-125` and `internal/fabricengine/hostgit.go` at the type doc and the two refusal sites. The manifest held neither the background file nor those comments.

I created no throwaway repositories.
