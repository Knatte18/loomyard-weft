---
round: 1
focus:
  - "internal/adoptcli/foreground.go, both ResolveAccount call sites: after a refusal following AddPair, trace a re-run of `lym adopt` where the pair is already present (including the takeover path). Settle whether a run can be taken over or started without the account being resolved afresh on this machine, and whether each refusal's named way forward leads out."
  - "battencli.ResolveWorktreeAccount with its two keepRow values in wire.go, and claudeengine's PickAccount and DropAccount: for crash, refusal and resume orders around Add, settle whether a new worktree can keep a stale row of its slug, whether a rebuild keeps its row, and whether every refusal D5 lists (unregistered number, missing directory or login, absent beam) stops creation with no fallback and names a way forward."
  - "Callers of hubgeom.TaskSettingChain across the tree (hubgeom, battencli, beamcli, loomcli, reedcli, dobby): the chain now reads the board and is a list of places. Settle whether any caller reads the board once per key or more than once per tick, whether a new board-read failure path breaks a caller that worked without it, and whether any caller still assumes the old worktree-parent chain."
  - "hubgeom.TaskSettingChainFromBoard, engineworktree.go's override of Places[0].Entry, and dobbyengine.lookupWithPlace: settle each place kind against D2 for beams on and off the board, an open or done beam as chain head, plain projects with and without a worktree here, a slug the board lacks, project loops, and beam.account versus every other per-task key."
  - "boardengine.checkProjectRunSettings and the boardcli upsert checks: settle whether a plain project's run_settings values pass the same per-key check as a task's, how empty or null module and key values are treated, and whether every write path that can set run_settings or flip an entry to a beam applies the refusal."
  - "D11 in the README render (render.go, beammodes.go, hubgeom/beammodes.go): compare the rendered shape with what D11 asks for (an account column, own values only, each beam's own value, none for a beam absent on this machine). Check what a beam or root with no value of its own shows."
  - "boardcli/accountlisting.go and boardengine/listedaccount.go: settle the inherited marking for the root row, template-decided values and slugs of each entry kind, when the row account is shown, what a failure for one entry or a missing registration costs the listing, and whether resolving per entry has side effects or costs a read-only listing should not have."
  - "pairteardown.dropAccountRow and the other paths that remove a task worktree from a machine: settle whether every such path drops the row and whether the keeper built there reads the right hub account file."
  - "The decision record's Added after Discussion entries: settle, for each, whether this task's diff has to carry something for it or the tree at the review base already holds it, especially the re-resolution on takeover."
  - "docs/reference/claude-accounts.md, pattern/PATTERN-config-layers.md, the glossary, the README, package doc comments and _lym/landing/summary.md: check each claim against the code as the diff leaves it, including the D12 wording criteria and the Merge danger door and blast radius."
  - "Rewritten tests (dobbyengine/tasksetting_test.go, hubgeom/tasksetting_integration_test.go, battencli/accountpick_integration_test.go, adoptcli/adopt_test.go): settle whether any earlier assertion was dropped or loosened, and whether each acceptance criterion's named case is covered, including the adopt refusal and the teardown row drop."
---

Round 1 seed.
The answer key is the decision record alone, with its Added after Discussion entries.
The entries above are open questions, not findings.
