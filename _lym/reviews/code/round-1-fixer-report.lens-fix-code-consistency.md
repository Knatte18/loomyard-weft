```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking that the F2 and F4 fixes agree with the sibling docs, callers and cross-references around them, and that F2's set is fully covered.

Findings whose set I left unchecked: none. F1 and F3 are decision findings and were not fixed. F4's premise is a single call site, `runTenterMount`, and `run` is its only caller.

No findings.

- **F2:** I reran the search for the claims that `run` goes through `RunRoot` and that every command prints JSON with exit 1, across the repository's markdown and Go, excluding `_lym`, `.lym` and `.scratch`.
  - The only remaining match is the line the fix itself added: `docs/overview.md:478`. The research report at `docs/research/claude/code-mode-web-research-2026-11-16/report.md:176` matched too, but it records a dated measurement and does not state the dispatch contract.
  - The only module list with a **quarry** bullet is the one in `docs/overview.md`, and the new **tenter** bullet sits beside it.
  - `_lym/landing/summary.md:15` already says the tenter invocation runs outside `clihelp.RunRoot`, which agrees with the new overview text.
- **F4:** The new `lym tenter: <err>` line agrees with the PATTERN section's "Its subtree runs as tenter's own binary runs it". No doc or test claims the mount prints nothing for a non-ExitError error. `tentermount_test.go` only drives ExitError paths, so its exact-stderr assertions still hold.

I created no throwaway repository.

Tool calls:
1. Grepped the markdown for the dispatch, JSON and quarry module-list claims, and the tenter lines in `summary.md` and the PATTERN file, to rerun F2's search and check F4's siblings. My context did not hold the rest of the repository's docs.
2. Grepped `.md` and non-test `.go` files for other "every/all commands print JSON" phrasings, to cover the members of F2's set that the first search's exact wording would miss.
