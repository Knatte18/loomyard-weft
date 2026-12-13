```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency-lens check of the fix's change set. No list requested; three findings, all LOW.

1. **LOW**, card 2 (`02-gitexec-real-git.md`), Intent: the new wrapped-run sentences contradict the two "every spawn" sentences beside them.
   - "Every git spawn of the package resolves its program through `RealGit`" now sits above "inside the wrapper git resolves from the host process's PATH".
   - The unchanged `doc.go` instruction also says "every spawn of the package resolves through `RealGit`".
   - An implementer following it would write a `doc.go` claim that is false for a wrapped run. Both sentences should except the git that a wrapper starts.

2. **LOW**, `00-overview.md`, Tier0 budget: the new "card 8 0.1" entry has no twin in card 8.
   - Card 8 adds the `TestSkipStencilSeed_HonoursTheAnnotation` row but states no tier0 figure for it.
   - Its only tier0 sentence, about `TestRun`, says "It adds nothing to a tier0 run."
   - Every other card in that list states its own figure.

3. **LOW**, card 4 (`04-fabricengine-host-git-request.md`), The run: the antecedent of "which" moved.
   - The text reads "`ResetMoving` with a `ReadFloor` that runs `hostGitFloor` again, which tries the push round and remote-refs locks, reads the floor and origin's tip under them".
   - "which" now reads as `hostGitFloor` taking the locks, contradicting the bullet just above, where `ResetMoving` takes them and calls `ReadFloor` under them.

The other cross-references I checked agree: the renumbered card references, the `gitCallerScope` order across the overview, card 5 and card 6, the moved gitrepo methods (card 3 and card 4), the lookup signatures (cards 7 and 8) and the `docs/overview.md` edits.

Tool calls: none. No throwaway repositories created.
