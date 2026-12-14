---
round: 4
focus:
  - "Card 7 (`_lym/plan/07-gitshim-reading.md`, the `reset` bullet and `Lookups`) and card 8 (`_lym/plan/08-gitshim-run.md`, `realLookups`): does every lookup that decides whether a call is passed to the real git, `IsCommit` included, read the repository the call names through `--git-dir` and `--work-tree`, and can any `reset` that moves a ref of the code store still be passed, such as one with `--soft` or `--hard`, or a commit followed by a bare `--`? Do the two cards agree on the signature, and do the planned `TestRead` rows reach these inputs?"
  - "Card 4 (`_lym/plan/04-fabricengine-host-git-request.md`, **Edit:**, **The mark.** and **ImpactSummary:**): is the reflog mark built where the reason literal lives (`const hostRunReason` in `internal/fabricengine/hostgit.go`, against `moveOwnRef` in `internal/fabricengine/destroy.go`, which takes a reason argument), and is what the trusted reflog then lists, the host merge-in and webster's host reset included, consistent with the decision record and the other cards?"
  - "Card 4 (**Uses:** and **The facts.**, the `OwnName`, `OwnTip` bullet): is the pair's branch read the way `internal/fabricengine/hostreset.go` and `hostmerge.go` read it, through `NewTopology(cfg).PairOwnBranch`, with every symbol that needs listed under **Uses:**?"
  - "Does every entry added to `_lym/discussion/decision-record.md` on 2026-12-14 that amends a card appear in the card it names?"
---
The entries cover the commit-or-path reading of `reset` in the shim, card 4's two readings of landed host code, and the carry of the decision record's amending entries.
