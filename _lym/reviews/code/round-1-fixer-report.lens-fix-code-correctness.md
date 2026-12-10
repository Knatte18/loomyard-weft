```yaml
lens: fix-code-correctness
outcome: reported
```

Findings (lens fix-code-correctness):

1. **LOW**: `preflightTableError` on a missing conditional fragment. The fix is the Preflight loop `for _, name := range darnengine.ConditionalPassageStencils()` in `internal/loomcli/darnwiring.go`.
   - `stencilstore.Read` returns an `os.ReadFile` error ("read stencil %q from %s") when the file is missing.
   - A missing file is not a `NewerBoardCopyError`, so `preflightTableError` appends "build the darn writer table: …; way forward: fix the config or model spec it names".
   - That way forward fixes nothing about a missing stencil file, and "build the darn writer table" is wrong for a plain file read. This is the same defect F4 raised for the labels read, repeated in the new loop.
   - Run with an absent `darn-fragment-bug-entry.md`: the error reads `build the darn writer table: stencilstore: read stencil "darn-fragment-bug-entry" …: no such file; way forward: fix the config or model spec it names, then re-step`.

2. **LOW**: the new Preflight fragment-read loop has no test. `wiring_darn_test.go` (~228–255) covers only the unfilled marker, the model-spec refusal and the newer `darn-fragment-make-change-gated`.
   - Nothing fails if the loop is removed. The F5 premise was that a newer or missing fragment surfaces only at the spawn.
   - The rubric excludes a missing single-case test unless the break lands wrong code. A fragment that is newer or missing at the spawn halts the run there rather than landing wrong code, so I give this LOW only.

3. **LOW**: the `TestAsk_LeavesOutOnlyTheRunParentBlock` doc comment is stale. The edit removed the head-equality assertion, but the doc still says "It is Directive's non-interactive text less its run-parent block". The test no longer checks that claim.

4. **LOW** (unchecked premise): F3 puts `{{.review_base}}` into the brief, which the Code-Bouncer row reads. `rubric.go:59` fills it as `noteOrNone`, and `bouncer.go:2010` sets `notes.ReviewBase` only when `cfg.ReviewBase != nil`. A Bouncer config without that func, or an empty base, renders "git diff none..HEAD" in the seed's brief.
   - I did not trace whether every Code-Bouncer row sets `ReviewBase`.
   - The `rubric_test.go` change does pin the marker's presence in the brief, and the red-check showed it fails when the line is removed.

Checked and fine:
- `entryLabelsError` embeds `error` and defines `Unwrap`. `errors.As(err, &labels)` is valid for the value type, and the type is returned unwrapped from the `darnTable` closure, so `preflightTableError` sees it.
- Wrapping a `NewerBoardCopyError` still goes through `errors.As`.
- The removed `strings.Cut` leaves `full` in use and the file compiling. The `settings_test.go` removal leaves `got` and `present` in use, since the earlier `got, present =` assignments remain.
- `ConditionalPassageStencils` returns a fresh slice, so callers cannot mutate package state.

Throwaway repositories created: none.

Tool calls made, 2:
1. A `grep` of `shedadapters/*.go` for `ReviewBase` and `noteOrNone`, plus `stencilstore.Read` from `reconcile.go`. My context lacked how the marker is filled and what `Read` returns on a missing file.
2. Nothing further.
