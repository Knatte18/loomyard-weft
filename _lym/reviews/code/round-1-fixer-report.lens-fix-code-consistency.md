```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 and F2 fix in `internal/quarrycli/move.go` (commit `1bc7c8929`).

Sets left unchecked: none for F1 or F2 as located. For F2's wider premise (refusals that name a scratch file without its prefix), I checked by reading `move.go` in context, not by a new search.

- **LOW**, changed text: the F2 fix, `filepath.Join(dir.Name(), name)` in `replaceFile`.
  Only this one refusal gives the full path; other errors for a scratch destination still show the scratch-relative name.
  `destinationDir.ReadFile(destinationName)` (`move.go:144`), `sameFile`'s `destinationDir.Stat`, `MkdirAll` and the `OpenFile` calls in `replaceFile` run on an `os.Root` opened at the scratch directory, and `moveLines` returns their errors unwrapped.
  For example, `.scratch/notes/nope.go:3` on a missing file is refused as `openat notes/nope.go: no such file or directory`, which reads as a repository path.
  This rests on `os.Root` putting the name it was given into its `PathError`; I did not run it.
  The review named only the dangling-link refusal, so this is a sibling of it, not a regression from the fix.

F1: the added help sentence agrees with `openDestinationDir` and the anchor handling in `cli.go`. `docs/overview.md:1829` says only that the destination may lie under the link, which does not contradict it.
F2: the search for the message text found no test or doc that asserts it.

Tool calls: none.
