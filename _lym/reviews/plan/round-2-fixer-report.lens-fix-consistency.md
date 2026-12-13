```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the round-2 fix against its sibling cards, rows and cross-references.

1. **LOW** — card 7 `Repo` lookup ("with `RealPath` applied to each path it gives") and card 8 `realLookups` ("`RealPath` is applied to non-empty values only")
   - **What is wrong:** both sentences now read as covering `Prefix`, which is relative to the toplevel. `RealPath` is `filepath.EvalSymlinks` with a cleaned-path fallback, so on `Prefix` it would resolve against the shim's own working directory.
   - **Evidence:** card 7 lists `Repo`'s `CommonDir`, `Toplevel` and `Prefix`, then has pathspecs rewritten as `path.Join(Prefix, p)`.
   - **Change:** name `CommonDir` and `Toplevel` in both sentences.

Everything else in the change set agrees with its siblings. That covers the `UnderGitShimRoot` to `IsGitShimDir` rename, the script header across cards 1, 2 and 9, the card 2 index and commit line, and the new `TestRead` and tier1 rows against card 7's refusal table.

Outside my lens: card 9's untouched "`GitShimRoot()`, which the session's own start made" does not hold when a tented program has moved the state home.

No tool calls made, and no throwaway repository created.
