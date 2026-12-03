```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's code for correctness, tracing each function and branch through concrete inputs.

**Each function or branch, the case I ran, and whether it is correct**

- `lineCount`, empty data `[]byte{}`: the newline count is 0 and the `len>0` guard is false, so it returns 0. Correct.
- `lineCount`, `"a\n"`: it returns 1, which matches `wc -l`. Correct.
- `lineCount`, `"a"` with no trailing newline: it returns 1 where `wc -l` gives 0. The doc comment ("a last line without a newline included") says this is intended. Gofmt'd files always end in a newline, and the ratchet matches the `wc -l` output I measured for all 41 files. Correct.
- `lineCount`, `"a\nb"`: it returns 2. Correct.
- `fileLengthFailures`, nil `lengths` and nil `ratchet`: ranging over a nil map does nothing, and sorting a nil slice returns nil. Correct.
- Unlisted file at 1000 lines: case 1 is false (1000 is not over 1000) and case 2 matches, so there is no failure. Correct; the boundary is inclusive, as the entry asks.
- Unlisted file at 1001 lines: the "past the cap; split" message. Correct.
- Listed at 1500 with entry 1500: no case matches, so no failure. Correct.
- Listed at 1501 with entry 1500: the "past its ratchet entry … cut it to 1500 … or split" message. Correct.
- Listed at 1400 with entry 1500: the "lower the entry to 1400" message. Correct.
- Listed at 1000 with entry 1500: the "within the cap; remove its ratchet entry" message. Correct; it fires before the shrink case, so it never asks to lower the entry to an under-cap number.
- Listed entry already at or under the cap (entry 900, file 950): the `lines <= cap` case fires and says to remove the entry. That is the right outcome for an entry that should never be in the list. Correct.
- Ratchet entry with no scanned file (a deleted file, a `_test.go` path, or a path outside the roots): the second loop says "no such production Go file; remove its ratchet entry". Correct.
- Ordering: `sort.Strings` over the whole set, so the output is deterministic whatever the map iteration order. Correct.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, scan step: `scankit.Walk` with `Roots{"internal","cmd"}`, the default `Filter=Prod` and the default ext `.go`. `Rel` is relative to the module root, so its keys match the ratchet's `internal/...` keys. Directories whose names contain `testdata`, and the `_lym`/`.lym` directories, are skipped. The callback runs serially in `collect`'s returned order, so the unsynchronized map write is safe. Correct.
- The same test, walk failure (unreadable file or root): `Walk` calls `t.Fatalf` with the error, so no error is swallowed. Correct.
- The same test, vacuous scan (wrong module root or empty tree): the scan count falls below `fileLengthMinFiles` (1000), so `RequireFloor` calls `t.Error`. The tree holds 2258 files today, so the floor does not trip on a valid tree. One gap: on a vacuous scan, the stale-entry loop also reports all 41 entries as "no such file". That is noise, not a wrong verdict. Correct.
- The same test, against today's tree: all 41 lengths in the ratchet equal the `git ls-files` + `wc -l` counts. There are no untracked or ignored `.go` files under `internal/` or `cmd/`, and the filesystem count (2258) equals the tracked count, so the guard passes with no slack. Correct.
- `TestFileLength_FailuresNameTheFix`: comparing `strings.Join` output treats nil and empty `want`/`got` alike, and each row's expected string is a literal rather than computed. Correct.

**Findings**

None. No branch I traced gives a wrong result, swallows or misreports an error, or leaves inconsistent state. The evidence is `cmd/lym/filelength_test.go:80-162` in the diff piece `002-cmd-lym.diff`, and `internal/testkit/scankit/scankit.go:140-225`.

**Tool calls**

None. Everything my lens needed was already in the inherited context.

I created no throwaway repositories.
