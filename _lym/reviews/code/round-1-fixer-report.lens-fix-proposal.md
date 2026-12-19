```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the reviewer's proposals the fix carried out (F2's description sentence, F3, F4, F5). Two LOW findings.

1. **LOW**, `_lym/landing/summary.md`, `## Design decisions`, "A long history can cost one more `git` process" (F2's proposed sentence).
   It names only diverged tips, but an ahead tip can also start two processes where one `rev-list` ran before.
   - Take a local tip more than the walk limit ahead of its upstream. `IsAncestor(local, upstream)` cannot find `local` within a long upstream history, so it runs `merge-base`. `IsAncestor(upstream, local)` then needs `upstream` "within a few hundred commits of ref" (the `IsAncestor` doc in `internal/gitrepo/ancestry.go`), so it runs `merge-base` too.
   - Where in-process answering is declined (wrapped handle, replace ref or grafts, another ref backend, redirected environment), every ahead or diverged tip costs two, whatever the history length.

2. **LOW**, `internal/gitrepo/doc.go`, the changed-paths sentences (F5's proposed list).
   The list still leaves out a case where git answers: a pathspec on a handle off a checkout root.
   - `changedPathsInProcess` returns `errAskGit` when `len(q.Pathspec) > 0` and `r.geometry()` fails (`internal/gitrepo/treereads.go:202-206`). The review's own focus verdict names this fallback.
   - A per-worktree ref is a full ref name that also goes to git (`commitOf`, `internal/gitrepo/inprocess.go:103-104`).

I found nothing wrong with F3's sentence or F4's reworded merge-base bullet.

Tool calls:
- grep of `changedPathsInProcess` and the `MergeBase` wiring in `landingdeps.go`: neither body was in context.
- grep of `geometry`, `commitOf`, `CurrentSHA`, `readsInProcess` and `fabricengine.Open`: their fallback conditions were not in context.

No throwaway repository was created.
