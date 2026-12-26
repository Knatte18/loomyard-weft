```yaml
lens: code-correctness
outcome: reported
```

Task: judge the correctness of the code the diff changes (`internal/pattern`, plus one comment in `internal/lymcwd`).

**List: branch, case run, verdict**

Each case was traced by hand.

- **`Check`, whitespace-only overview** (`"  \n\n"`, no `pattern/`): gives `empty-overview`, then `checkBackgrounds(root, nil)`. Reading a nil map is safe. Correct. With `pattern/` present, every file is reported as an orphan, as before, and is now also size-checked. Correct.
- **`Check`, absent overview**: returns early with no background check. Unchanged from before. Correct.
- **`Check`, normal end**: `named` is keyed by base name and compared to `e.Name()`. Correct.
- **`checkBackgrounds`, `ReadDir` fails because `pattern/` is missing**: returns nil. A linked file that is missing is still reported as `unresolved-link`. Unchanged. Correct.
- **Directory under `pattern/`**: skipped before the name and size checks. Correct.
- **Named file, 0 bytes**: no finding. Correct.
- **Named file, exactly 10,240 bytes**: `>` is false, so it passes. Correct.
- **Named file, 10,247 bytes**: one finding, "10247 bytes, 7 over the 10240 cap". The arithmetic and the format arguments match. Correct.
- **Unnamed file over the cap**: two findings with the same subject. `SliceStable` keeps the orphan finding before the oversize one. Correct.
- **`ReadFile` fails** (dangling symlink or no read permission): one finding, then `continue`, so `len(data)` is never used on a failed read. The test fails visibly, but the finding kind is wrong; see the finding below.
- **`maxBackgroundBytes = 10 * 1024`**: the longest file is 9,868 bytes, so every file passes. Correct.
- **New `TestCheck` row**: the background file is named and 7 bytes over. It expects one kind and the exact message, and the numbers are literals off the cap. Correct.
- **`TestOverview_RealFilePassesCheck`**: calls `Check(os.DirFS(root))`, so the cap applies to the real tree. Correct.
- **`orphans` rename**: no reference to the old name is left under `internal/` or `cmd/`. Correct.
- **`internal/lymcwd/enforcement_test.go`**: only a comment line was removed. The map entries and the scan are unchanged. Correct.

**Findings**

1. **NIT, `design`, `internal/pattern/check_test.go:132`**: a background file that cannot be read is reported as `oversize-background`.
   - **Case:** a dangling symlink at `pattern/PATTERN-a.md`. `e.IsDir()` is false and `ReadFile` fails, so the finding is `oversize-background` with the message "cannot read …".
   - **Why it matters:** the kinds are documented as "the stable identifiers of what Check reports" (`check_test.go:21`), and here the kind says something false about the file.
   - **Impact:** small. The message is right, the test still fails, and `Kind` is only printed.
   - **Fix:** give the read failure its own kind, such as `unreadable-background`.

**Tool calls**

- One `Bash` call: `internal/pattern/overview_test.go`, plus a grep for the new names and the old `orphans(`. My context lacked the real-tree caller of `Check` and proof that no old reference remained.

I created no throwaway repositories.
