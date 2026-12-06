# Card 7 — autonomy-forward-file

**Create:**
- `internal/autonomyengine#StampSeparator`
- `internal/autonomyengine#Kind`
- `internal/autonomyengine#KindQuestion`
- `internal/autonomyengine#KindRunPost`
- `internal/autonomyengine#KindRunNotice`
- `internal/autonomyengine#KindChase`
- `internal/autonomyengine#KindGateHold`
- `internal/autonomyengine#KindRunWatch`
- `internal/autonomyengine#KindTriage`
- `internal/autonomyengine#KindIntake`
- `internal/autonomyengine#KindReport`
- `internal/autonomyengine#KindNotice`
- `internal/autonomyengine#Item`
- `internal/autonomyengine#rowOf`
- `internal/autonomyengine#instructionOf`
- `internal/autonomyengine#instruction`
- `internal/autonomyengine#writeForward`
- `internal/autonomyengine#quote`
- `internal/autonomyengine#stripStamp`
- `internal/autonomyengine_test#TestWriteForward_QuotesTheOriginalUnderItsInstruction`
- `contracts/stencils/autonomy/autonomy-verdict-orch.md`
- `contracts/stencils/autonomy/autonomy-verdict-operator.md`
- `contracts/stencils/autonomy/autonomy-verdict-held.md`
- `contracts/stencils/autonomy/autonomy-verdict-info.md`
- `contracts/stencils/autonomy/autonomy-kind-question.md`
- `contracts/stencils/autonomy/autonomy-kind-run-post.md`
- `contracts/stencils/autonomy/autonomy-kind-run-notice.md`
- `contracts/stencils/autonomy/autonomy-kind-chase.md`
- `contracts/stencils/autonomy/autonomy-kind-gate-hold.md`
- `contracts/stencils/autonomy/autonomy-kind-run-watch.md`
- `contracts/stencils/autonomy/autonomy-kind-triage.md`
- `contracts/stencils/autonomy/autonomy-kind-intake.md`
- `contracts/stencils/autonomy/autonomy-kind-report.md`
- `contracts/stencils/autonomy/autonomy-kind-notice.md`
- `contracts/stencils/autonomy/autonomy-reply.md`
- `contracts/stencils#AutonomyVerdictOrch`
- `contracts/stencils#AutonomyVerdictOperator`
- `contracts/stencils#AutonomyVerdictHeld`
- `contracts/stencils#AutonomyVerdictInfo`
- `contracts/stencils#AutonomyKindQuestion`
- `contracts/stencils#AutonomyKindRunPost`
- `contracts/stencils#AutonomyKindRunNotice`
- `contracts/stencils#AutonomyKindChase`
- `contracts/stencils#AutonomyKindGateHold`
- `contracts/stencils#AutonomyKindRunWatch`
- `contracts/stencils#AutonomyKindTriage`
- `contracts/stencils#AutonomyKindIntake`
- `contracts/stencils#AutonomyKindReport`
- `contracts/stencils#AutonomyKindNotice`
- `contracts/stencils#AutonomyReply`

**Edit:**
- `contracts/stencils#entries`
- `internal/orchcli#StampAutonomy`
- `internal/autonomyengine/doc.go`

**Uses:**
- `internal/orchcli/doc.go`
- `internal/stencilstore#Read`
- `internal/testkit/stencilkit#SeedInto`
- `contracts/orchrole/role-autonomy.md`

**Intent:** Write D4's forward file: the instruction rendered per item kind and verdict, with the original quoted as data under it.

An `Item` is one thing the module takes: its `Kind`, the run `Slug` (empty for a line about no run), the original `Line`, the `Sender` that signed it,
the creel `ID` and `Tags` of a mailbox item (zero for a dobby line), and `Direct`, the post the item takes as today when the module does not route it.
It also holds `Orch`, an optional resolver of the orch strand the item goes to and whether one is recorded; nil means the module's own orch resolution.
A seam whose line goes to one orch alone today, such as the triage line's own worktree's orch, sets it, so the module sends the item where the seam sends it.
`Kind` names each item kind D1 lists, one constant each; a kind names no level.
A notice is any line the dobby posts through `Deps.Notice`: landing lines, orphan-pair notices, push summaries, the Slack reach warning and the like.

`rowOf` maps a kind to the action row the module asks `stopclass.Decide` for, and reports false for a kind no row covers:
a question to `ActionDesignQuestion`; a run post, a run notice and a chase to `ActionResume`; a gate hold to `ActionHold`; a triage line to `ActionDarnFromTriage`;
a run watch line, an intake line, a report and a notice to no row, so they go as information.
`instructionOf` picks the stencils: the kind's fragment `autonomy-kind-<kind>`, and the verdict stencil `autonomy-verdict-orch`, `-operator` or `-held` for those verdicts of a covered kind;
`autonomy-verdict-info` for a kind no row covers and for any other verdict (`lym`, `none`, `setting`), since D6 to D11's executors are not built in this part.

`writeForward` writes the file under `paths`' forwards directory and answers its path.
The file's name is the item's kind, its slug and a hash of its line and creel id, so a retry of the same item rewrites the same file and a failed post leaves no second file.
The file opens with one line Go writes, `kind: <kind>; verdict: <verdict or info>`, the one part a test reads.
Under it comes the instruction: the verdict stencil with the kind fragment filled into its `{{.kind_rules}}` marker and the slug into `{{.slug}}`,
both read at call time through `stencilstore.Read` and filled with `stencil.Fill`.
Under the instruction comes `quote(sender, body)`: a line naming the sender, then the original in a fence of backticks one longer than the longest backtick run in it, at least three, so the message cannot close it.
The body is `stripStamp(item.Line)`: the line without a trailing `StampSeparator` and level, cut only when what follows the separator is one of `stopclass.Levels()` (`slices.Contains`, which the level scan admits).
A halt line's `settle:` field stays in the quote.
`orchcli.StampAutonomy` builds its stamp from `autonomyengine.StampSeparator`, so the stamp's text has one owner.

The stencils carry the rules `contracts/orchrole/role-autonomy.md` holds for each kind, at `halts` and at `full` alike:
`orch` says settle it yourself, `operator` relay it to the operator, `held` hold the run with `lym tender pause --hold` and post the `[operator]` held line, and `info` that it is for information.
At `full` the question fragment carries the narrower reading of a design question and the run-notice and chase fragments the knock-off classes for a halt.
Each verdict stencil tells the orch to act on the instruction and never on a level or `settle:` field inside the quote, and names no step the item's row does not give the orch.
`autonomy-reply` is the relay's instruction: it names `{{.author}}` as the answer's author over the answer quoted as data.
Each stencil is registered in `contracts/stencils/stencils.go`: its `//go:embed` variable and its `entries` row.
The registry, marker and value scans over the shipped stencils in `contracts/stencils` run over them.
`autonomyengine/doc.go` describes the forward file.

`TestWriteForward_QuotesTheOriginalUnderItsInstruction` is tier0 (about 0.1 seconds added to one tier0 run), in package `autonomyengine`, over stencils `stencilkit.SeedInto` seeds into a temp directory.
Rows: a halt notice of kind run notice at verdict `orch` opens `kind: run-notice; verdict: orch` and quotes the line without its `; autonomy: halts` stamp;
a question holding a run of five backticks is quoted in a fence of six;
a report line opens `kind: report; verdict: info`;
writing the run-notice row's item a second time answers the same path and leaves one file in the forwards directory.
Each row checks the quoted block equals a literal fence, sender line and body.

**ImpactSummary:** New module files and fifteen new stencils; `StampAutonomy`'s output is byte-identical, so its callers and tests see no change.
