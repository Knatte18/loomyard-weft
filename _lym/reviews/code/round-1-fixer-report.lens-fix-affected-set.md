```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set — checked F8, F4, F10 and F3. I left F1, F2, F5, F6, F7, F9 and F11–F14 unchecked, since none of them has a set premise.

**F8: no findings.** After the fix, the only `GrantRound` comparisons outside tests are `extraround.go:23-24` and `escalationfacts.go:53`. `extraround.go:23` is the intended "any held grant" check. All the round-equality sites (`AwaitsOperator`, `RuleBudget`, `extraRoundReading`, `grantExtraRound`, `rulingPrecondition`) now go through `GrantedHere()`.

**MEDIUM — F4 twin left unfixed.**
- Changed text: the `Decision for` exclusion added to the discussion stencil, `darn-template-write.md` and the two `darn-fragment-make-change` files.
- Summary: `contracts/stencils/loom/loom-rubric-discussion-review.md:99` still reads any `Decision for <slug>:` note as answering a question.
- Evidence: line 99 says "Neither is a question an `Added after Discussion` entry or a board note titled `Decision for <slug>:` already answers". An arbiter ruling note carries that title, so the discussion reviewer would treat it as answering a question. The reviewer's `fix` named only three sites, but the premise is every reader of that title.

**LOW — F10 twin: the `continue` help text.**
- Changed text: the orch-role extra-round sentence at `orch-role.md:222`.
- Summary: `internal/loomcli/circling.go:656` still says "It runs one more round only below the perch's hard cap and is refused at or past it".
- Evidence: the `--extra-round` paragraph a few lines below that line contradicts the sentence. The orch-role sentence at line 222 now has the exception beside it, so only the help text is stale.

**F3: no findings.** `bouncer-fragment-decide-operator.md:4` is the stencil the arbiter now overrides. The arbiter stencil states the override, so changing the Bouncer fragment is not needed.

Tool calls (1 of 6 used, no throwaway repositories created):
- A combined grep covering `GrantRound` uses in non-test Go, `Decision for` readers in contracts and internal, and stale "only below the hard cap" and "take no action" twins. My context held no repo-wide search for these.
