```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1 and F2 that the fixer carried out as proposed.

No findings.

- **F2:** I tried to build a case where the `t.Fatalf` on a missing `@{u}` is wrong, meaning a legitimate call site whose Bolt checkout has no upstream. I found none. `hubforge.CopyHub` copies a board that `internal/hubforge/template_test.go:151` asserts has `@{upstream}`. Both callers, at lines 427 and 637, use that fixture and follow a real commit with `FABRIC_SKIP_PUSH=""`. The file has no build tag, so the gate's default tiers run it, and that run passed with the new `Fatalf` in place. If the checkout had no upstream, the `Fatalf` would have failed it. Caveat: the fixer's gate output did not name `TestConfigOverRealHub` as run.
- **F1:** The proposed clause breaks nothing. The `docs/research/README.md` index entry matches the study preamble's `outcome`, and `status: open` is kept in both places. The clause names "the board" and "the records push lock", and both terms are already in this study's text.

I created no throwaway repository.

Tool calls made:
1. `grep` of `internal/configcli/configcli_integration_test.go` for build tags, test names and the two call sites. I needed it to see whether the test is gated by a build tag and where the calls sit, which my context lacked.
