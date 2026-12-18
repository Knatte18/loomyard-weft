```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's stated purpose.

**Walkthrough list**

- **D1** (battencli `beamTemplate`, base `.`, build adds `b`, `m`, `p` with `SkipPush`): purpose met. The existing mechanism already carries option pairs through `AddPairWith` in a build (`internal/battencli/beamguard_integration_test.go:27-36`).
- **D2, template build** (a one-repository base holding pair `p`): purpose met as designed. Today `requireBoardAtUpstreamTip` reads `refs/heads/main` of the one origin, which is the code tip (`template.go:252`), so a check that follows the board's upstream is needed, as D2 says.
- **D2, copy fold** (same case): purpose met as designed. My scratch run under git 2.53.0 showed `push --force origin HEAD` writing `refs/heads/main` despite `remote.origin.push`, so the fold must change, as D2 says.
- **D2, slot key** (two registrations of anchor `.` and pairs `[p]`, one on each hub kind): the purpose is met by `Registration.Key` alone, not by the stated mechanism. **Broken claim**, finding F1.
- **D3, template build** (two-origin base, second clone): purpose met. The second clone's walk pushes a board commit (`hub.go:389`), and the record's first-board catch-up then puts both HEADs at the tip.
- **D3, copy** (same case): purpose not shown. The first board's amend makes a commit that does not fast-forward from the second board's HEAD, and the second board also carries a relocated, uncommitted `.lym-warp`. **Broken step**, finding F2.
- **D4** (battencli catch-up subtest: `t.Setenv("BOARD_SKIP_GIT","1")`, `NewOneRepoHub`, then `AddPairWith` with `SkipPush`): purpose not met. The grouping key omits the process environment the start state was built under. **Finding F3.**
- **D5** (a writing test copies; `SharedHub` takes only a `Shape`): purpose met (`template.go:488`).
- **D6** (part 1, then parts 2 to 4, each landed before the next): purpose met. Part 1's battencli figure is measured before battencli moves in part 3.
- **D7** (part 1, fabricengine before and after runs): purpose met. `measured` is the run record's start time (`gatecli/report.go:314`), and a cached package records no cost (`gatecli/counters.go:313`), so a matching `measured` shows the run reached the tests. The record's reason is wrong, though (finding F4).
- **D8** (fabricengine `builderCallCap` = 66, build sites folded into helpers): purpose met.
- **D9** (part 1 docs, part 4 study preamble and index entry): purpose met.

**Findings**

- **F1, LOW, consistency, `decision-record.md` D2 ¶1:** D2 says the one-repository mark in the shape's name "keys the template slot", so the two hub kinds never share a key.
  - Evidence: `slotFor` keys registrations by `registration.Key` (`internal/hubforge/template.go:139`). `Shape.name()` keys only `shapeRegistrations` (`template.go:85-91, 98`), and D2 leaves that closed set unchanged.
  - So the mark separates no registration's slot. The Key the package author picks does that, and slotFor fails a reused Key.
  - The D1/D2 criterion's "each copy gets its own template" then holds by construction.
  - Fix: state that `Registration.Key` separates registrations, including ones that differ only in hub kind or second clone, and keep the mark only for failure names.
- **F2, MEDIUM, design, `decision-record.md` D3 ¶3:** "it then brings the second hub's board to that pushed tip" names no step that can do it.
  - Evidence: `commitRelocatedBinding` amends the board's HEAD and force-pushes it (`template.go:478-479`). The new tip's parent is the old tip's parent, so the second board's HEAD (the old tip) is not its ancestor, and a fast-forward or `pull --ff-only` fails.
  - Relocation also rewrote the second board's working-tree `.lym-warp` (`template.go:593-594`), so that file is dirty against its HEAD.
  - Only a fetch followed by a hard reset, or a checkout of the new tip, ends clean. The record should name that, along with the second hub's prime cwd that `hubAt` needs. `hubAt` rebases only `template.hub` and `template.primeCwd` (`template.go:521-537`).
- **F3, MEDIUM, design, `decision-record.md` D4 ¶1:** D4 groups tests by "the same pairs, options, anchor and hub kind" but leaves out the process environment set before the hub and pairs are built.
  - Evidence: `internal/battencli/catchup_integration_test.go:217-220` sets `BOARD_SKIP_GIT=1`, then builds a one-repository hub and adds pair `alpha`. A build's TB refuses `Setenv` (`template.go:358`), and a template build runs under the binary's own environment.
  - So a template of the same pairs, options, anchor and kind is a different start state.
  - Fix: add the environment (and any closure option, such as `BackoffSleep` or `Hold`) to the grouping key, and leave such tests built per test.
- **F4, LOW, consistency, `decision-record.md` D7 ¶2:** the claim that Go's test cache "would replay an old cost line" is wrong.
  - Evidence: lym leaves a cached package out of the record's costs (`internal/gatecli/counters.go:313, 346`), so the old `latest` entry stays, with its older `measured` time, which is the run record's start (`report.go:313-314`).
  - The `measured` check still works, but its stated reason should say a cached or carried run adds no entry. The record should also name `--no-carry`, the flag the study's method used (`docs/research/test-git-call-sources.md` Method), for "uncached".

Tool calls: none. Throwaway repositories created: none.
