```yaml
lens: fix-code-consistency
outcome: reported
```

Lens: fix-code-consistency over F1 and F2.

**Findings**

- **LOW** — the new clause is a single line over 120 characters, in both `docs/research/area-trial-lyt-steps-4-7.md` (preamble outcome, line 13) and `docs/research/README.md` (index entry, line 384).
  - The line is "a hub-wide config write commits and leaves the push to the board's background pusher, so it no longer waits on the records push lock;". It runs about 133 characters of text.
  - The `prose` skill's line-break rule caps a line at under 120 characters and says to split at a clause boundary. Here that is a break after "pusher,".
  - The neighbouring lines in both files stay under 120.

**Sets checked, no finding**

- **F1, the preamble and index pair.** The grep for the study's name and the stock phrase "nothing has yet acted on the other findings" found three sites: the study's preamble, its `README.md` index entry and the first trial's own entries. Both of the study's sites carry the new clause in the same place, before the closing phrase, with `status: open` kept.
  - `docs/research/area-trial-lyt.md:13-14` and `README.md:375-376` belong to the first trial. They only point to the second trial and don't repeat its outcome, so they need no clause.
- **F2, the callers of `assertBoardCommitUnpushed`.** There are two, at `configcli_integration_test.go:427` and `:637`. Both now hit the `t.Fatalf` when the Bolt checkout has no upstream.
  - The doc comment's last sentence ("A Bolt checkout with no upstream ... passes.") was removed, so it matches the new behaviour.
  - No other helper in `internal/configcli` has the same early return on `@{u}`.

**Findings whose set I left unchecked**

- F2's unverified premise is that the `hubforge.CopyHub` Bolt checkout has an upstream. I didn't re-verify it. The `hubforge` template test at `internal/hubforge/template_test.go:151` asserts `@{upstream}` resolves on the copy's board, so it is plausible. A run of the two configcli tests that reach the new `t.Fatalf` would confirm it.

**Tool calls**

1. One `grep` across the repository for the study name, the stock phrase, `assertBoardCommitUnpushed` and `@{u}`. My context lacked the other sites that cite the study and the other callers of the helper.

No throwaway repositories were created.
