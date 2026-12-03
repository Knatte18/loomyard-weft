```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fix carried out (F3, F4, F5).

1. **MEDIUM**, `docs/research/no-fake-other-modules/mail-board.md:133`, F4's replacement text: "the recorded GitHub stand-in the real-GitHub test adds" says no recorded GitHub stand-in exists yet, but one does.
   - `internal/testkit/ghrec/ghrec.go:1` reads "Package ghrec stands in for GitHub's REST and GraphQL API". Its `Replay` is an `http.RoundTripper` under a go-github client, and its tier3 test records against real GitHub. Today its scenarios drive a pullrequest client.
   - Sibling rows call it "the one recorded GitHub stand-in" (`loom-landing.md:95`, also lines 145, 155 and 187).
   - `hubissues` is built on go-github and `githubclient` (`hubissues.go:12-14,71-76`).
   - What is missing is therefore `hubissues` recordings and a way to bind `hubissues` to a replay client, not a stand-in. The new wording invites building a second one. "The real-GitHub test" is also defined nowhere in the inventory.
   - A holding form: "`beamcli`'s `List` wiring, its board filter over a real board and `hubissues` over recorded GitHub answers in the recorded GitHub stand-in; …".

2. **MEDIUM** under the rubric ("states a behaviour the code does not hold"), though the case is narrow: `_lym/landing/summary.md`, F5's sentence "otherwise it returns what it did".
   - The reorder cuts both ways. If an entry that records an issue is removed while the GitHub read runs (`boardengine/board.go:348` `RemoveTask`; `RecordedIssues` walks only live tasks, `intake.go:81-89`), the old order left the issue out and the new order lists it.
   - When the board load and the GitHub read both fail, the returned error is now GitHub's rather than the board's.
   - A holding form: "The recorded set is now the board as it stands after the GitHub read, so an entry recorded or removed during the read counts", with no "otherwise unchanged" claim.

F3: no finding. The comment matches the test: `Created` is compared in the loop and `Handle` is checked nowhere.

Outside my lens: the review's F1 `fix` says no GitHub stand-in kit exists under `internal/testkit`, and `ghrec` disproves that. This bears on the parent's ruling on F1.

Tool calls (4):
- Grep of the inventory docs for GitHub stand-in wording: my context lacked the sibling rows outside `mail-board.md`'s excerpt.
- Verdict definitions, `RecordedIssues` and `RemoveTask`: my context had neither the definitions' text nor the `boardengine` code.
- Listing and package doc of `internal/testkit/ghrec`: my context only had the review's claim that no kit exists.
- Grep of `hubissues` for its GitHub client: my context lacked how `hubissues` reaches GitHub.

No throwaway repositories created.
