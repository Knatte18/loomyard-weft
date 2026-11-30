Checked every claim the fix added or rewrote against the code at HEAD. Two are wrong and one needs a qualifier; the rest hold.

**Findings**

1. **MEDIUM** — card 3, "The worktree seam tests" (rewritten for F13): the reconcile stamp check is placed on the wrong side.
   - The new text says fabricengine's `fakeWorktreeSeam` drops "the reconcile stamp check and the `hubreconcile` import, since no subtest left there clones through `CloneAndWire`". It also says the moved fabriccli subtests get a recorder "handed only the reconcile stamp check… the one check that stays on the `fabriccli` side".
   - Evidence: `walkRan` is read only at `worktreeseam_integration_test.go:223`. That line is in the subtest "A hub made through the clone and a pair added to it each fire one made event" (`:215`), which stays in fabricengine and is not among the four moved subtests (`:277`, `:294`, `:325`, `:424`). None of the moved subtests reads `walkRan`; a grep of lines 270–470 finds no read of it.
   - So the check the plan drops from fabricengine is still asserted there, and the check it hands to fabriccli is read by nothing.

2. **MEDIUM** — card 3, Intent (rewritten for F9): one sentence is false.
   - The text says "None of those five drives a verb this part moves through a package above fabric".
   - Evidence: `spawn_status_integration_test.go:99` runs `clihelp.ExecuteIn(fabriccli.Command(), …, []string{"add", "added"})`. That drives add, a verb this part moves, through `internal/fabriccli`. The same paragraph says this itself ("driving the CLI's add only to start the status pusher").

3. **LOW** — card 11, the `FieldCloneHub` sentence for F19: "the one-argument form asks no reset target and leaves its hub to `resetHub`" leaves out the refusal.
   - Evidence: `resetHub` calls `checkResetTarget` first (`clone.go:937-938`), and the one-argument path reaches `resetHub` at `clone.go:521`.
   - So today a reset-target refusal does reach the one-argument form, through `ActionHubReset`'s runner. The field read is right, but the sentence should say the refusal still comes through `resetHub`.

**Claims that hold**
- **Card 8:**
  - Each named error exists: `fetch warp branch…` and `create worktree…` (`add.go:535`, `563`), `ErrStrayPathKept` (`destroy.go:1425`), `wire junctions: %w` (`add.go:717`), `commit parent branch record: %w` (`add.go:756`).
  - The hook runs after `AppendRef` and before `rollbackAdd` (`add.go:571-580`).
  - The probe order matches `add.go:477-503`.
  - `createGitWorktree` returns zero tokens on failure.
- **Card 9:** the error is returned after `rollbackSwitch` (`checkout.go:109-121`).
- **Card 11:** `teardownHub` takes a `cause error` (`clone.go:1309`).
- **Card 6:** the per-name origin reads go through `firstOnOrigin`, one `ls-remote` per name (`pairbranch.go:165-178`, `233+`). The records origin is listed only after a `/<slug>` match (`pairbranch.go:203-215`).
- **Card 2:**
  - `json.MarshalIndent` output opens with a bare `{` line.
  - `TestWorkspaceContent` swaps `LymBinary` and is not parallel.
  - `seed` writes the config before `RegenerateHubWorkspace` (`spawn.go`).
- **Cards 7 and 10:** `Refusal.Error` joins with `"; "`, and the core's refusals spell `way forward: ` (`pushside.go:215-223`).

**Tool calls**
- One grep and sed over `worktreeseam_integration_test.go` (`walkRan` readers and subtest lines), `clone.go:925-945` with the `resetHub`/`teardownHub` signatures, and `pairbranch.go:165-178`. My context held only partial greps of those files, without those lines.
