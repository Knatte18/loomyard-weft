```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, tracing each function and branch the diff adds or changes, with concrete inputs.

**List: each function or branch, the case run, and whether it is correct**

1. **`removedByLaterCard`, Stat branch, `dir` exists.**
   `os.Stat` returns nil, `errors.Is(nil, fs.ErrNotExist)` is false, so it returns false and the target is kept. Correct.
2. **`removedByLaterCard`, Stat fails with an error other than not-exist** (EACCES, or ENOTDIR from a path component that is a file).
   It returns false and the target is kept. This is the conservative choice and is correct.
3. **`removedByLaterCard`, `dir == "."`.**
   The root always exists, so it returns false. Correct.
4. **`removedByLaterCard`, missing dir, only cards with lower or equal numbers.**
   The loop skips them all and returns false. Correct.
5. **`CardPackages`, test row 1: extensionless file `internal/gone/record#`, edited by card 1 and deleted by card 2, gone from disk.**
   - `targetDir` maps the self glyph to unit `internal/gone/record`, with no extension and `namesGo` true.
   - `isFile` is false because the file is missing, so the dir stays `internal/gone/record`.
   - `removedPackage` is false because `writtenTo` is true. `NamesGo` is true.
   - `removedByLaterCard`: the path is missing, and card 2's covers hold `internal/gone/record#`.
   - `refRemovesDir`: `RefMember` returns false for the self glyph, and `RefScope` gives scope `internal/gone/record` with `isFile` false, so `scope == dir` and the target is dropped. Correct.
6. **`CardPackages`, test row 1: Go directory `internal/gonedir/gone.go` edited by card 1, `internal/gonedir` moved by card 2.**
   - Card 1's entry has dir `internal/gonedir` and `NamesGo` true.
   - Card 2's Move source is in `removedRefs`, and `RefScope` on the plain path gives scope `internal/gonedir` with `isFile` false. That equals `dir`, so the entry is dropped.
   - Card 2's own Move entry is not DeleteOnly but has `NamesGo` false and `holdsGo` false, so it is skipped.
   - Correct, and without the new rule this row would list both paths, so it fails as it should.
7. **`CardPackages`, test row 2: `internal/disk/disk.go` edited by card 1, `internal/disk` deleted by card 2, still on disk.**
   Stat finds the directory, so the target is kept. Correct.
8. **A still-later card writes the path again: card 1 edits `x/a.go`, card 2 deletes `x`, card 3 creates `x/b.go`.**
   - After all three cards, `x` exists and is kept. Correct.
   - If the gate runs before card 3, card 1's entry is dropped, but card 3's own entry still lists `./x`, which is missing. That is the old behaviour for a card that has not run yet, not a regression.
9. **Cards passed out of order (ids `2,1`).**
   `removedByLaterCard` compares `card.Number`, not position, so the result does not depend on order. Correct.
10. **`refRemovesDir`, file branch: card 1 edits `x/a.go`, card 2 deletes `x/a.go`, and `x` is gone.**
    `path.Dir("x/a.go") == "x"`, so the target is dropped. While `x` still holds other files, the Stat check keeps it, which carries the doc's "once that directory holds nothing else" clause. Correct.
11. **`refRemovesDir`, Rename old side: card 2 renames `x/a.go` to `y/a.go` and `x` is gone.**
    The old side is a cover, the file branch matches `x`, so `x` is dropped and `y` is kept. Correct.
12. **`refRemovesDir`, member glyph cover such as `pkg#Func`.**
    `RefMember` is true, so it returns false. Correct.
13. **`refRemovesDir`, package self glyph or external test glyph `x_test#`.**
    `RefScope` maps it through `GoPackageDir` to `x`, and the directory and descendant check matches. Correct.
14. **`refRemovesDir`, a ref that maps to no unit** (a handle the plan's language cannot parse).
    `RefScope` returns not-ok, so it returns false and the target is kept. Correct.
15. **`refRemovesDir`, a removed extensionless file and its parent directory: card 1 targets `internal/gone` as a Go package, a later card deletes `internal/gone/record#`, and `internal/gone` is gone.**
    - `RefScope` gives scope `internal/gone/record` with `isFile` false, so the ref goes down the directory branch.
    - `scope == dir` is false, and `HasPrefix("internal/gone", "internal/gone/record/")` is false, so it returns false.
    - The parent is kept and `./internal/gone` reaches `go test` although it is missing. **Incorrect against the doc comment** (finding F1).

**Findings**

- **F1. Severity LOW, class `design`, location `internal/planparser/targetdirs.go:255-258` (`refRemovesDir`).**
  - Summary: a removed extensionless file never counts as taking away the directory it lies in. `RefScope` reports `isFile` false for a ref with no extension, so the ref goes down the directory branch, which matches only the file's own path and the paths under it.
  - This contradicts the function's doc at `targetdirs.go:244`, which says "A removed file takes away the directory it lies in, once that directory holds nothing else."
  - Reaching it needs the parent directory listed by an earlier card and emptied only by the removal of the extensionless file, which is a narrow case.
  - Evidence: `targetdirs.go:244`, `targetdirs.go:251-258`, and `RefScope` at `targetdirs.go:330-336`.
  - Fix: correct the doc to say an extensionless file ref is read as a directory. Or, when the ref is a path with no extension, also test `path.Dir(scope) == dir`. Gating on the path being missing keeps either choice safe.

No other wrong result, swallowed error or inconsistent state was found in the changed code.

Tool calls: none. Everything I needed was already in context. I created no throwaway repositories.
