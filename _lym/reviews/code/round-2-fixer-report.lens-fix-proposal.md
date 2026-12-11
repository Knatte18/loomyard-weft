```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposals the fixer applied as proposed (fix-proposal lens).

One LOW finding:

- LOW. Changed text: `docs/tenter-network.md`, `## What tenting disables`, the new sentence "Only these four refuse inside a tent."
  - The proposal makes the list exclusive, but tenting also turns off other GitHub writes without refusing them.
  - Evidence: `internal/fabriccli/fabric.go:1027` says a new pair's detached push is skipped by "the skip variables and a tent …, as they do every detached push" (`internal/runpusher/start.go` checks the tent mark).
  - Read with the section title, "only these four" tells a reader that tenting disables nothing else. A tented detached push is skipped without a word, which is neither one of the four refusals nor a push the `github` route refuses.
  - Fix: limit the sentence to refusals that name a way forward, or add the detached-push skip to the list.

Proposals I checked and found sound:
- "their REST calls do not go through the `github-api` route" holds. No non-test Go code reads `LYM_GITHUB_API_URL` or names `github-api` as a route, so lym's REST clients do not go through the route.
- The `tentedCloseRefusal` rewording keeps the asserted prefix, "the board is written, but closing an issue of the hub's repository is a GitHub write" (`internal/boardcli/intake_test.go:633`).
- The selfreport test row still matches "file the report as a board note" (`internal/selfreportcli/cli_test.go:390`).

I created no throwaway repositories.

Tool calls:
1. Grepped `internal` for tent-aware non-test Go files and `docs/tenter-network.md` for the route names, to find which commands react to a tent. My context had only the files the finding named.
2. Grepped for `LYM_GITHUB_API_URL` and GitHub REST client packages, to test the "REST calls do not go through the github-api route" claim. My context had no REST client code.
3. Grepped for `GITHUB_API_URL` and `github-api` across `internal`, as a broader version of call 2.
4. Grepped the tent-aware candidates (runpusher, fabriccli, beamcli and others) for refuse, halt or skip lines, to test the claim that only four commands refuse. My context did not have those files.
