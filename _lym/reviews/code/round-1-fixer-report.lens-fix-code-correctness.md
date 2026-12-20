```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fixer's change set.

No BLOCKING or MEDIUM findings. Three LOW, all in `replaceFile` (`internal/quarrycli/move.go`). They come from reading the code; I ran none of them.

1. **LOW: hard-linked names.** The F2 fix takes the `Within` branch when `os.SameFile` matches, then `replaceFile(repo, sourceFile, moved)` renames a new file over `sourceFile` only.
   - Input: `hard.go` is a hard link to `sub/a.go`, then `move sub/a.go:3-4 sub/hard.go`.
   - `a.go` gets the moved text, `hard.go` keeps the old inode and old content, and the answer still says `"to": hard.go`.
   - No block is lost, but the named destination is unchanged. F2 named hard links, and the previous `repo.WriteFile` would have updated both names.
2. **LOW: dangling destination link.** The doc comment says "a symbolic link stays a link to the rewritten file", which does not hold here.
   - Input: `sub/link.go` points to the missing `new.go`, in append form.
   - `ReadFile` returns `ErrNotExist`, `EvalSymlinks` fails, so `name` stays the link and `repo.Rename` replaces the link with a regular file.
   - `new.go` is never created. The previous `WriteFile` followed the link.
3. **LOW: read-only files.** A mode 0444 source or destination used to fail at `WriteFile` with a permission error. The temporary-plus-rename now replaces it and restores 0444, so the move succeeds on a write-protected file.

Checked with no finding:
- `linemove` `cut`, `blockOf` and `insert`.
- `moveDestinationOf`.
- The unconditional `MkdirAll`: Go's `Root.MkdirAll` accepts an existing directory or a link to one.
- `sharesLines`: Rust `mod` and `trait` and TypeScript namespaces own their members, and C# namespaces are not symbols.
- The `quarry` read-only allow list.

Tool calls (2 of 6):
1. Go's `os/root_openat.go` `rootMkdirAll`, plus a grep of quarry's extractors: the context held neither.
2. Spans of quarry's `rust.go`, `csharp.go` and `typescript.go`: needed to see which containers are minted as symbols.

I created no throwaway repositories.
