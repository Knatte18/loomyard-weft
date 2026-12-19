```yaml
lens: fix-proposal
outcome: reported
```

Task: the fix-proposal lens, challenging the proposals the fixer carried out.

**1. MEDIUM. Card 1's new Move lines and Intent paragraph (F3): the proposed list leaves two of the same kind of helper behind.**
- `peerLink.writeHoldingFixture`, a module seeder, stays at `farmpeerlink_integration_linux_test.go:191`.
- `peerLink.setPolicy`, which writes the farm server's policy file, stays at `farmpeerlink_integration_linux_test.go:246`. It is a config writer, sibling to the `setKeys` that card 1 now moves.
- The added paragraph says "So do the seeders, config writers and rig methods the other farm files declare", which is false while these two stay.
- D3's acceptance says "no other test file declares a hub seeder, config writer or step runner". Card 1 neither moves these two nor says why they stay.

**2. MEDIUM. Card 8's new sentence on the `TestExitCodeOf` and `TestRunTierStrayFiles` steps (F2): the steps cannot be carried out as written, because a helper has nowhere to go.**
- `TestRunTierStrayFiles` calls `strayLinePrefix` (`strayfiles_integration_test.go:109`), declared at line 53 of that file.
- Card 1 moves `newStrayRepo`, `strayRequest` and `strayRun`, but not `strayLinePrefix`.
- Card 8 removes `strayfiles_integration_test.go` as "left empty" and has no Move line for the helper.
- The step, now in `test_integration_test.go` with no build constraint, would reference an undeclared function. A runtime skip does not help compilation, so the helper needs an unconstrained home, such as a Move in card 8 or card 1.
- The gap predates this round, but it sits in the same move that F2's fix elaborates.

No concrete breakage found in the other proposals carried out (F1, F4 as recast by the F5 ruling, F7–F11). The recounted figures for cards 4, 5, 9 and 13 agree with the `Run`-call counts read.

Tool calls: 1. A grep of `internal/gatecli` for writer helpers, `setPolicy` and `strayLinePrefix`. My context showed only parts of those files and no full list of writer helpers.

No throwaway repositories created.
