# Card 7 — autonomy-forward-file

**Create:**
- `plan:internal/autonomyengine#StampSeparator` -> `const StampSeparator = "; autonomy: "`
- `plan:internal/autonomyengine#Kind` -> `type Kind string`
- `plan:internal/autonomyengine#KindQuestion` -> `const KindQuestion Kind = "question"`
- `plan:internal/autonomyengine#KindRunPost` -> `const KindRunPost Kind = "run-post"`
- `plan:internal/autonomyengine#KindRunNotice` -> `const KindRunNotice Kind = "run-notice"`
- `plan:internal/autonomyengine#KindChase` -> `const KindChase Kind = "chase"`
- `plan:internal/autonomyengine#KindGateHold` -> `const KindGateHold Kind = "gate-hold"`
- `plan:internal/autonomyengine#KindRunWatch` -> `const KindRunWatch Kind = "run-watch"`
- `plan:internal/autonomyengine#KindTriage` -> `const KindTriage Kind = "triage"`
- `plan:internal/autonomyengine#KindIntake` -> `const KindIntake Kind = "intake"`
- `plan:internal/autonomyengine#KindReport` -> `const KindReport Kind = "report"`
- `plan:internal/autonomyengine#KindNotice` -> `const KindNotice Kind = "notice"`
- `plan:internal/autonomyengine#Item` -> `type Item struct`
- `plan:internal/autonomyengine#rowOf` -> `func rowOf(kind Kind) (stopclass.Action, bool)`
- `plan:internal/autonomyengine#instructionOf` -> `func instructionOf(kind Kind, verdict stopclass.Verdict, covered bool) instruction`
- `plan:internal/autonomyengine#instruction` -> `type instruction struct`
- `plan:internal/autonomyengine#writeForward` -> `func writeForward(stencilsDir string, paths Paths, item Item, in instruction) (string, error)`
- `plan:internal/autonomyengine#quote` -> `func quote(sender, body string) string`
- `plan:internal/autonomyengine#stripStamp` -> `func stripStamp(line string) string`
- `plan:internal/autonomyengine#TestWriteForward_QuotesTheOriginalUnderItsInstruction` -> `func TestWriteForward_QuotesTheOriginalUnderItsInstruction(t *testing.T)`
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
- `plan:contracts/stencils#AutonomyVerdictOrch` -> `var AutonomyVerdictOrch []byte`
- `plan:contracts/stencils#AutonomyVerdictOperator` -> `var AutonomyVerdictOperator []byte`
- `plan:contracts/stencils#AutonomyVerdictHeld` -> `var AutonomyVerdictHeld []byte`
- `plan:contracts/stencils#AutonomyVerdictInfo` -> `var AutonomyVerdictInfo []byte`
- `plan:contracts/stencils#AutonomyKindQuestion` -> `var AutonomyKindQuestion []byte`
- `plan:contracts/stencils#AutonomyKindRunPost` -> `var AutonomyKindRunPost []byte`
- `plan:contracts/stencils#AutonomyKindRunNotice` -> `var AutonomyKindRunNotice []byte`
- `plan:contracts/stencils#AutonomyKindChase` -> `var AutonomyKindChase []byte`
- `plan:contracts/stencils#AutonomyKindGateHold` -> `var AutonomyKindGateHold []byte`
- `plan:contracts/stencils#AutonomyKindRunWatch` -> `var AutonomyKindRunWatch []byte`
- `plan:contracts/stencils#AutonomyKindTriage` -> `var AutonomyKindTriage []byte`
- `plan:contracts/stencils#AutonomyKindIntake` -> `var AutonomyKindIntake []byte`
- `plan:contracts/stencils#AutonomyKindReport` -> `var AutonomyKindReport []byte`
- `plan:contracts/stencils#AutonomyKindNotice` -> `var AutonomyKindNotice []byte`
- `plan:contracts/stencils#AutonomyReply` -> `var AutonomyReply []byte`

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
