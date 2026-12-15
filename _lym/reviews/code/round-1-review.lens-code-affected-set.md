```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set review of what the `vetted` to `vetted_comments` change forces outside the lines it touches.

**List: per change, the set found**

1. Field `ImportRequest.Vetted` becomes `VettedComments *int`:
   - `importIssue` and `ImportIssue` in `internal/boardengine/intake.go`: covered.
   - `intakeImport` in `internal/boardcli/intake.go`: covered.
   - `intakeguard_test.go` and `dobbyintake_realgithub_test.go`: covered.
   - No reference to the old field is left.
2. New field `InboxIssue.CommentCount`:
   - Its one production builder, `inboxIssue`, sets it: covered.
   - The real-GitHub test sets it. The `intakeguard_test.go` literal leaves it zero, which matches `new(0)`: covered.
3. Payload key `vetted` becomes `vetted_comments`:
   - `intakeImportPayload`, the Use token (held by `payload_test.go`), the Long fields and the example: covered.
   - `role-intake.md`, `autonomy-kind-intake.md`, `docs/overview.md`, board `SKILL.md` and both `doc.go` files: covered.
   - `intake_test.go` and `intakestrand_test.go`: covered.
   - `beam-template-intake.md` never named the key: nothing needed.
4. `WaitsForVetting` message:
   - Callers `intakestart.go`, `issueToClose` and `intakeguard.go` pass it through: covered.
   - Tests assert ``report it `waiting` `` (kept) and `"vetted_comments"` (updated): covered.
   - `beam-template-intake.md` step 1 refers to the refusal only by meaning: still true.
5. New count-mismatch refusal:
   - The orch's handling in `role-intake.md`, plus `SKILL.md` and `docs/overview.md`: covered.
   - The intake strand cannot reach it, since `ImportIssue` refuses its vetting first: nothing needed.
   - The count includes import pointers, which `list --full` hides: **not covered in the operator-facing texts**, finding 1.
6. Dobby's `[dobby intake]` line (`waitingClause`) and its tests: they name no key, so nothing is needed.
7. `intake import` Long text shortened for the cap: one statement lost, finding 2.
8. Rule documents:
   - No PATTERN change is declared and none landed. `PATTERN-tent-exits`, `PATTERN-refusal-way-forward` and `PATTERN-github-auth` stay true.
   - The `vet-issue` row in `stopclass` and `docs/overview.md` stays true.
9. Commit messages: the `Root-Cause:` trailer names the defect the diff removes. There is no departure trailer, and none is needed.
10. Stencil wording: both prompt texts keep the rule that only the operator vets. No rule is dropped or weakened.

**Findings**

1. **LOW, consistency**, `internal/boardcli/intake.go:118` and `:128-130`; also `plugins/ly/skills/board/SKILL.md:288-289`.
   - **Summary:** No operator-facing text says that `vetted_comments` counts lym's own import pointer comments, which `lym board intake list --full` leaves out. An operator who reads the issue through that verb gives a count that is too low. The import is then refused with "the newest N came after the vetting", which is false in that case.
   - **Reach:** only an open, unrecorded issue that carries a pointer, such as one reopened after its entry was removed.
   - **Evidence:** `inboxIssue` sets `CommentCount: len(comments)` (`internal/boardcli/intake.go:447`), while `intakeList` prints `carriedComments(read.Comments)`. `SKILL.md` says "`list --full` and the body leave out lym's own pointer comments". Only Go comments state that pointers are counted.
   - **Fix:** say in the help and `SKILL.md` that the number is every comment GitHub shows on the issue, lym's pointers included. The help must stay under the 2000-byte cap (`cmd/lym/clitree_test.go:169`).

2. **NIT, consistency**, `internal/boardcli/intake.go:123-125`.
   - **Summary:** To fit the cap, the help dropped "the slug being the entry folded into for a fold" and replaced the list of error fields with "the printout". The first statement now stands nowhere in the help, the package doc or `SKILL.md`.
   - **Evidence:** the removed lines in `005-internal-boardcli.diff`; `internal/boardcli/doc.go` has no match for "folded into"; `SKILL.md:277` says only "prints the slug, issue, labels and dropped labels". The cap's own message says to move overflow into the package doc.
   - **Fix:** state the fold's slug in `internal/boardcli/doc.go`.

**Tool calls**

1. Searched for "vetting", "vets" and "unvetted", and read `internal/dobbyengine/intake.go`'s line builders: my context had only the "vetted" matches and no dobby code.
2. Read `beam-template-intake.md` and the `intake import` row of `help_test.go`, and searched for the trimmed help text: none of these were in the manifest.
3. Searched `internal/boardcli/doc.go` for the dropped help statement and checked the diff for PATTERN files: my context held only part of that `doc.go`.

I created no throwaway repository.
