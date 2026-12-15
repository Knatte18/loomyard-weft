```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked each function and branch the diff adds or changes through concrete inputs.

## Cases run

| # | Function / branch | Case run | Result |
|---|---|---|---|
| 1 | `removedRefs` | Card with no target groups: `CardCovers` returns nil and the Move loop adds nothing. | Correct |
| 2 | `removedRefs` | Card with a Delete group, a Move group and a Rename pair: gets the Delete refs, the Rename's `Old` side, then the Move refs. `CardCovers` builds a new slice, so appending to it shares nothing with the card. | Correct |
| 3 | `removedRefs` + `targetDir` | Move of a symbol glyph such as `internal/x#Foo`: maps through `GoPackageDir` to `internal/x`. The directory stays, `isDir` is true, and the package is kept. | Correct |
| 4 | `removedFrom` | A ref that `targetDir` rejects (a handle or an unparsed glyph, `ok=false`) is skipped and never added. | Correct |
| 5 | Drop branch (`removedFrom[td.Dir] &amp;&amp; !isDir`) | Delete `internal/gone/gone.go` plus Move `internal/gone/gone_test.go`, directory absent: the Move entry is dropped and the result is nil. | Correct; this is the reported bug |
| 6 | Drop branch | Move `internal/disk/disk_test.go`, directory present: kept. | Correct |
| 7 | Drop branch | One card with Delete `internal/x/old.go` and Create `internal/x/new.go`, where the implementer never created `new.go`, so the directory is gone. Before the diff the Create entry was kept and `go test` failed on the missing directory. Now `removedFrom["internal/x"]` is true and `isDir` is false, so the Create's package is dropped and the gate passes. | Wrong (F1) |
| 8 | Drop branch, batch | Card 1 removes every file of `internal/x`; card 2 creates `internal/x/y.go` but did not. Gated as one batch with `--card 1 --card 2`, card 2's Create entry is dropped and the gate passes. | Wrong (F1) |
| 9 | Drop branch, batch | Card 2 really re-created the directory: `isDir` is true and the package is kept. | Correct |
| 10 | Drop branch | The cards removed every `.go` file but the directory stays, holding a `testdata/` subdirectory or a non-Go file. `isDir` is true, so the package is kept, and `go test ./internal/x` still fails with "no Go files". | Wrong (F2) |
| 11 | `isDir` | Stat error other than not-exist (permission), or the path is now a file: returns false, so a removed directory is dropped and the error goes unreported. Before the diff, a `NamesGo` entry was kept and `go test` reported the error. `holdsGoFile` also turns a read error into false, but only for entries that do not name Go. | Swallowed error (F3) |
| 12 | Rename old side in `removedFrom` | `CardTargetDirs` gives only the `New` side, so an old side's directory reaches the drop branch only when another target of the cards names it. No wrong result found. | Correct |

## Findings

**F1 — MEDIUM, design**
- **Location:** `internal/planparser/targetdirs.go:114`
- **Summary:** The drop branch also removes a directory where a card has a Create or Edit target. If the cards removed something from that directory and the planned file was never written, the gate now passes silently. Before the diff, `go test` failed on the missing directory.
- **Evidence:** `targetdirs.go:101-108` builds `removedFrom` from every removed ref across all cards. `targetdirs.go:114` drops any entry from `CardTargetDirs` in such a directory when it is absent, whichever group type put the entry there (`targetdirs.go:53-56`, where a Create or Edit makes `DeleteOnly` false and sets `NamesGo`).
- **Fix:** Drop an absent directory only when every target the cards place in it is a removal (a Delete ref, a Move source or a Rename's old side). Any other written target in that directory keeps it in the list.
- **Related:** The summary's claim at `_lym/landing/summary.md:13` that "A package a card should create but did not still reaches `go test`" is false in cases 7 and 8.

**F2 — LOW, design**
- **Location:** `internal/planparser/targetdirs.go:114`
- **Summary:** The test is "the directory exists", not "it still holds Go source". A package whose Go files were all removed but whose directory stays, because of a leftover `testdata/` or a non-Go file, stays in the list, and `go test` fails with "no Go files". That is the same failure class as the bug.
- **Evidence:** `targetdirs.go:114` and `targetdirs.go:165-168` (`isDir` checks only `IsDir`). `holdsGoFile` at `targetdirs.go:171-182` is already available.
- **Fix:** Use `removedFrom[td.Dir] &amp;&amp; !holdsGoFile(dirPath)` in place of `!isDir(dirPath)`, and delete `isDir`.

**F3 — LOW, design**
- **Location:** `internal/planparser/targetdirs.go:165-168`
- **Summary:** `isDir` treats every stat error, and a path that is now a file, as gone. A removed directory that cannot be read is dropped and its error is never reported; before the diff, `go test` surfaced it.
- **Evidence:** `targetdirs.go:166-167` returns `err == nil &amp;&amp; info.IsDir()`.
- **Fix:** Taking F2's fix removes this code path; otherwise drop only when `errors.Is(err, fs.ErrNotExist)`.

Tool calls: none.
