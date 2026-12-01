No findings.

The search for `DeriveWarpName` across all `.go` and `.md` files, excluding `_lym`, `.lym` and `.scratch`, shows every caller now calls `fabriccore.DeriveWarpName`. These are the five sites: `cloneflow.go:157`, `clone_adopt_test.go:161` and `:342`, `livestate_verbs_test.go:954`, and `warpbinding_clone_integration_test.go:149`.

No engine-qualified reference, doc mention or caller outside `internal/fabricengine` remains. The commit touches the five files the review named, and `clone.go` no longer defines the function.

Tool calls (1): one grep for `DeriveWarpName` repo-wide, plus `git show --stat 18c2d61de`. My context held only the pre-fix search, not the post-fix state or the commit's file list.

I created no throwaway repositories.
