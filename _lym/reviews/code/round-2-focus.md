---
round: 2
focus:
  - "internal/gitrepo/treepack.go `WorktreeChanges`: does the delta list every path whose raw worktree bytes, kind or executable bit differ from the base tree, whatever autocrlf, clean/smudge filters, assume-unchanged or skip-worktree say, and list as removed every tree path the worktree lacks?"
  - "internal/gatecli/farmrun_integration_linux_test.go `TestFarmRunSeesTheWorktree`: does a test fail when the base-tree path breaks, meaning the delta fails and the whole tree travels, or the removed paths never reach the farm's layout?"
  - "internal/farmserve/treestore.go `checkOut`: with a partial-clone caller whose objects are missing locally, and with the farm server's own global git config set, does the pack take and `checkout-index` still give the tree's raw blobs?"
---

Round 1 left the partial-clone and global-config cases of the tree store unrun, so the third entry asks for them to be driven in a repository.
