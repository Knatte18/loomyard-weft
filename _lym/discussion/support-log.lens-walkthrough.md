```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case and checked the end state against the decision's stated purpose.

**Per decision**
- **D1**, case: slackengine's mention-due rule as an unexported function with a table. Purpose met only with an extra step: slackengine's tests are 17 files of `package slackengine_test` and 1 of `package slackengine`. A table over an unexported function needs an internal test file or an `export_test.go` member. Finding 4.
- **D2**, case: creelengine's tented send judgement moved out of `Store.checkLocalSend`. The behaviour is kept, but the D2 criterion cannot be checked as written. Finding 5.
- **D3**, case: boardengine sync decisions (clean tree, push owed, skip env). Met: the rule is pure over read facts and the sync flow keeps the git effect.
- **D4**, case: one boardengine rig file. Not met as stated: the package has 18 `package boardengine` test files and 45 `package boardengine_test` files. Finding 3.
- **D5**, case: creelcli `TestCreelCLI` on one hub. Breaks: several subtests add a pair with the same slug to their hub. Finding 1.
- **D6**, case: delete `TestHelpSchema_LeafCommands`, covered by `TestCLI`. Met.
- **D7**, case: a new creelcli subtest calling `newRig(t)`. Purpose missed: the cap does not see it. Finding 2.
- **D8**, case: the "before" tier1 git calls of boardengine from `lym gate report`. Purpose at risk. Finding 6.

**Findings**

1. **MEDIUM — D5 (creelcli single hub).** One hub built once collides on the pairs the subtests add.
   - Evidence: in `internal/creelcli/cli_test.go`, the `post --parent` and `tented post --parent` subtests each call `hubforge.AddPairWith(t, r.hub, "b", …)`. `post --parent from a run` adds `"t"`.
   - `newRig` is called about 40 times and builds a hub and a daemon each time. On one shared hub, the second `"b"` add fails.
   - The log and stall assertions also read one shared journal, so they would see the other subtests' entries.
   - Fix: D5 should state the shape. One option is one hub template with per-subtest pair slugs and a daemon per subtest. Another is subtests run in order with distinct slugs. Either way, name which state is shared.

2. **MEDIUM — D7 (creelcli cap).** The cap counts call sites, not calls, so it cannot catch creelcli's regrowth.
   - Evidence: `scankit`'s `buildercalls.go` says "It counts call sites in the source, so a loop over one site counts once".
   - creelcli's hub per subtest comes from one or two `hubforge.CopyHub` sites inside `newRig`. A new subtest that calls `newRig(t)` adds no site.
   - D7's stated purpose, "a cap keeps a new hub step for what needs a hub", is therefore missed for the exact regrowth D5 removes.
   - Fix: say the cap guards only new builder sites. Or drop creelcli from D7 and record why. Or require that the rig builds its hub once and offers no per-test builder.

3. **LOW — D4 (one rig per package).** One rig file cannot serve both the internal and external test packages unless its helpers are exported.
   - Evidence: boardengine has 18 internal and 45 external test files, boardcli 8 and 9, creelengine 9 and 11.
   - Unexported helpers in a `package boardengine` test file are invisible to `boardengine_test`, and the reverse.
   - Fix: say the rig lives in the internal test package with exported helpers (the `export_test.go` pattern), or that tests move into one package flavor.

4. **LOW — D1 (unexported plus table in package).** The table must live in an internal test file, while most slackengine and boardengine tests are external.
   - Evidence: the package counts above.
   - This works, but it splits the package's tests across the two flavors and interacts with finding 3.
   - Fix: state where the tables go.

5. **LOW — D2 acceptance.** "Kept broad flows … pass unchanged in what they assert" has no stable referent.
   - D5 rewrites or merges the flows (`TestSync_Scenario` with `boardtest`'s `TestSync`, `TestCLI` trimmed), and D6 deletes wording assertions.
   - Evidence: D5 and D6 text against the D2 criterion.
   - Fix: phrase it as "each moved rule's refusal text and way forward are unchanged, as its table rows' literals show".

6. **MEDIUM — D8 / Constraints figures.** The "before" figure has no stated way to measure it on the merge base.
   - `package_costs`' `latest` is the newest record on this machine from any run. For example, boardengine's tier1 latest was taken at 14:49 on Neve, not by this run.
   - The `baseline` is a whole-package finalize figure for a tier, not the merge base.
   - Evidence: the report rows read in the exploration (`latest` with host and time; `baseline` with `raised_by`). The rubric item is "a prescribed measurement with no proof it reaches the changed path".
   - Fix: name the source of "before". One option is the package's tier1 `baseline` counts at the merge base. Another is a whole-package `lym gate test --tier 1` run of the package on the merge base, with the record's `git_calls`. Name the same source for "after".

Tool calls:
- `scankit/buildercalls.go` header plus the `package` clauses of each package's test files: I needed the cap's counting unit and the internal/external split, which the exploration had not shown.
- `internal/creelcli/cli_test.go` lines with `newRig`, `CopyHub`, `AddPairWith` and `t.Run`: I needed what each subtest builds, to walk D5's single hub.
