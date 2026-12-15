```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I checked the F1 and F2 proposals as carried out and could not build a case where either is wrong.

- **F1 wording:** "lines the call would otherwise have rewritten or reported" matches `keepFrozenLines` (`internal/planparser/renumber.go:428-451`). A frozen line is held only when it carried a `RewrittenRef` or a kept prose mention. A frozen line with a stale id, which `cardIDTokens` skips on the slug mismatch, gets neither, so it is unlisted. The text "a line an earlier call left stale can be missing" therefore matches the behaviour.
- **F1 first claim:** "older than the numbering before the call when an earlier call already renumbered" is correct. It does not say the numbering is always older, so it holds for a first call as well.
- **F1 sites:** the sites I saw in context agree with each other. These are the spec, both `--help` texts, `doc.go` and the `RenumberResult` doc. The `ProseMention` comment and the "A line in FrozenMentions is in neither of the other two" sentence still hold. I did not re-search the repository for other docs that describe frozen references.
- **F2:** "a card reference it did not rewrite" covers every use of the type. These are the prose mentions, the frozen-held lines holding card ids, and the frozen-held lines holding bare references.

Throwaway repositories created: none.

Tool calls beyond context:
1. `grep -n -A40 "func keepFrozenLines"` in `internal/planparser/renumber.go`: my context lacked that function body, which I needed to check which frozen lines are listed.
