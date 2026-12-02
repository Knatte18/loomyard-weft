---
round: 1
focus:
  - "internal/gitrepo/ancestry.go and the engine's pair readers: does each pair's ancestry, ahead and behind come from one `rev-list --left-right --count A...B` read, with the second count of 0 meaning B is an ancestor of A, and no paired `IsAncestor`, `CommitsNotIn`, `HasUnpushed` or `HasUnpulled` call left in fabric?"
  - "internal/gitrepo/gitrepo.go and cmd/lym/gitrepoboundary_test.go: does every new gitrepo read that runs git join `gitrepoPinnedRunBoundMethods`, and are the reads that use go-git routed through `readGoGit`?"
  - "internal/fabricengine/destroy.go, pushclassified.go, remoteleftover.go, worktreelist.go, linechange.go, dirtiness.go: does any engine file still parse git output, and does destroy.go keep its destructive git calls while its parsed reads move?"
  - "internal/gitrepo/treereads.go (WorktreeTree and its index directory): does a moved read remove only a temporary directory it made through `internal/lymtemp`, and does it keep the empty-list versus nil behaviour callers relied on?"
  - "Parser ports in internal/gitrepo (status, worktree list, ls-remote, ls-tree, diff-tree, numstat, `-z` lists, branch format, log): is each edge case the old engine parser handled, such as NUL separators, renames, quoted paths, detached or bare worktrees, and peeled tags, still handled, so what each verb leaves and which refusals it makes is unchanged (D8)?"
  - "Repositories whose `extensions.refStorage` is not `files`: does each in-process ref read keep the fallback to git?"
  - "D9 and the acceptance criteria: do the exported names and signatures outside fabric stay compatible, and do changes outside fabric (cmd/lym, tests asserting message text) stay within the two allowed kinds?"
  - "Tests: does the gitrepo ahead-and-behind test pin counts on both sides of a fork and a second count of 0 for an ancestor, and do the new gitrepo tests avoid duplicating each other or the engine's broad tests (test economy)?"
  - "pattern/PATTERN-gitrepo-client-boundary.md and internal/gitrepo/doc.go: does the changed prose match the code, and does it avoid naming the tooling that wrote the change?"
---

Seed focus drawn from the decision record's D4, D8 and D9 and the diff's file list.
