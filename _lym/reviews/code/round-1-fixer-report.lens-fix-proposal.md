```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the proposals behind F1, F2 and F3.

- **LOW**: `docs/dotnet-hub.md`, "Gate keys" section, the paragraph after the YAML (around lines 141-143). F3's proposal added one line under "Inert paths" and left this sibling paragraph stale.
  - **Text:** "Finalize carries that run from the green record when no commit landed between. It runs whole again only after a fix or a moved parent changed the tree."
  - **Case:** the worktree holds an earlier whole pass, an inert-only commit lands, then Parent-Align runs. Parent-Align is carried and writes an entry with `carried_from`, so no Parent-Align run exists on this tree. Finalize then runs whole, although no commit landed between Parent-Align and Finalize.
  - **Effect:** a reader would expect Finalize to carry whenever Parent-Align passed on the same tree. The paragraph should say that this holds only when Parent-Align ran there, not when it carried over inert files.

I built no breaking case for the F1 or F2 proposals.
- **Older binaries:** one rewriting the record keeps `carried_from`, because `keepUnknownInList` and `keepUnknownInStruct` in `internal/state/keep.go` preserve unknown keys on unchanged elements.
- **F2's parent merge base:** it leaves the parent's own changes out of the diff. Any package that depends on a branch change is still in the impacted set, so I found no skipped case that the change itself affects.

Tool calls:
1. `grep` over `internal/state/*.go`: how the decoder treats unknown keys, which my context did not show.
2. Read `internal/state/keep.go`: whether a rewrite by an older binary preserves `carried_from`, which my context did not show.
