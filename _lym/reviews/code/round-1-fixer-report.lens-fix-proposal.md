```yaml
lens: fix-proposal
outcome: reported
```

no findings

The fork's own checks turned up no breakage in any proposal. Embedded recipes are the only ones loom knows, so a `DiscussionApprovalRow` error on an unknown recipe name adds no failure that `profiles.Default` or the run itself wouldn't already raise. The F4 lookup only runs when `task.Discussed` is true. The grep found no leftover `docs` or `driver` profile text in the raddle template or proposal spec after F2's deletion.

Tool calls (1 of 6): one `grep` over `internal/loomrecipe/names.go` and the raddle stencil and spec. I read `parseEmbeddedRecipe` to see whether an unknown recipe name could make the F4 lookup newly fail, and checked for stale `docs` and `driver` mentions. The context held neither.

I created no throwaway repositories.
