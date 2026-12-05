---
round: 1
focus:
  - "Both stencils (`weaver-template-batch.md` step 2, `webster-body-implementer.md` header and step 2): settle whether the read bound the board entry asks for is carried the same way in each, and whether any other line in either stencil still tells the implementer to read every target and `Uses:` file."
  - "Stencil wording: settle whether the diff drops or weakens a rule the board entry did not ask to change, such as the journal `Reads:` starting span, the single-message read, the no-slices rule, or the no-re-read rule after a rename tool run."
  - "Webster header and step 2 cross-reference ('bounded as step 2 says'): settle whether the reference resolves to the right step in the rendered stencil, and whether a card's code read before its first edit stays consistent with the header's 'before you edit anything' timing."
  - "Package and `Create` targets: settle whether 'the files your change touches' for a package target and 'needs no read' for a `Create` target leave the implementer able to edit correctly, and whether the label spelling matches the plan spec's type labels (`**Create:**` in Weaver, `Create` in Webster)."
  - "The two allowlist entries in `internal/fslink/linkcalls_enforcement_test.go` and `internal/lymcwd/enforcement_test.go`: settle whether they fall inside the board entry's scope, whether the `account-dir-trials/` directory they name exists in the tree, and whether their `Why` text is true of it."
  - "Commit messages and trailers: settle whether the second commit's message explains an out-of-scope change, and whether any claim in either message is unsupported by the diff."
---

The board entry asks only to bound what the implementer reads for a long target list.
The stencil edits are the whole in-scope change, and the two test allowlist edits are the likely scope question.
