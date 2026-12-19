```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round-1 fix change set against its siblings, references and finding sets.

Sets left unchecked: none.

Findings:

- **LOW.** Changed text: the new `loomcli-pair-beam-git-cut` clause in `docs/research/test-git-call-sources.md` (preamble `outcome`) and on its Outcome line in `docs/research/README.md`. The clause reports a `internal/loomcli` fall from 5,447 to 5,058 but names no `loomcli` change. Its only actions are "built a primed pair template and folded hand-over, leftover and dobby run tests", all of them `pairteardown` or `beamcli` work, so a reader would credit the `loomcli` fall to them. The change description (`_lym/landing/summary.md`, "What changes") gives the `loomcli` cause: the landing and parent push flows copy the queue hub template, and two templates are dropped. The neighbouring entries each say what was done to the package whose figure they give.

I found nothing else:

- No Go or doc file still calls `newRegisteredRunsFixture` or names `dobbyrelay_test.go`, `beamRunHub` or the dropped `loomcli` and `pairteardown` templates.
- The removed test names that still appear in `docs/research` are in dated measurement reports.
- The pairteardown fixture comments agree with what the fixtures now hold.

Calls made (none wrote anything, and I created no throwaway repository):

- `git diff 100899c56 HEAD` over test files for removed declarations: my context showed only part of that diff.
- A grep for the renamed and dropped fixture and file names across the repo: the parent's search covered only `internal`, `cmd`, `docs` and `manual`, and ran before the edits.
- A grep for the removed test names and templates across the repo: not searched before.
- A grep over the changed packages' comments for consumer lists and fixture wording: several of those files were not fully in context.
