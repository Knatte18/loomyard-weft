---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/rewriteengine/grammar.go#visit
    summary: "In Rust, removing a comment makes rustfmt join the lines and drop a trailing comma; CommentsOnly counts the comma as code, so check puts the broken layout back, against the entry's rule that the formatter's layout change is right"
    fix: "In `internal/rewriteengine/grammar.go`, add a bool field to `grammar`, set for `rustGrammar` and `typescriptGrammar` only, that makes `visit` write nothing for a trailing comma: an anonymous `,` child that follows a named, non-comment sibling and whose next sibling, comments skipped, is the closing `)`, `]`, `}` or `>`. Leave it unset for Python, where `x[a,]` and `x[a]` differ, and do not apply it inside a Rust `token_tree`, where a macro reads the comma. A TypeScript elision such as `[,]` has no named sibling before its comma, so it stays code. Add to the Rust and TypeScript rows of `TestCommentsOnlyTellsCommentsFromCode` a call whose commented, multi-line arguments become one line without the trailing comma, and a macro call as a `code` case in the Rust row. Then change step 4 of `## A checker` in `contracts/specs/rewrite-coordinator-spec.md`: a file whose note says its formatter would change code is formatted by hand after the last `check` of its block and kept so, since a formatter keeps the code's behaviour, unless its diff shows a change of meaning. That covers what is left, such as rustfmt removing the braces of a match arm. Unverified: the node kinds tree-sitter gives each trailing comma, and that prettier drops the comma as rustfmt does; prettier was not run."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sourceformat/rustfmt.go#rustfmtRuns
    summary: "rustfmt also rewrites the modules a given file declares, and `lym rewrite check` neither notes nor restores them, so it can rewrite a file another worker is editing and leave files outside every area dirty"
    fix: "Make the rustfmt kind format only the files it is given: run the program once per file with the file's bytes on standard input and `--edition` as `crateEdition` answers, and write its standard output back only on exit 0, keeping the file's mode. rustfmt on standard input leaves `mod x;` alone, which was run and confirmed. `Tool.Run` and `verifyrun.Run` take no standard input, so start the program with `exec.CommandContext` under `toolTimeout`, and log the start and end through `internal/logger` as `Tool.Run` does. Run it from the file's own directory so that a nested `rustfmt.toml` still applies; that lookup is unverified. A failed run gives a note that names the file. Correct `internal/sourceformat/rustfmt_test.go`, which covers this file, and the sentences on rustfmt's modules in `internal/sourceformat/doc.go`. Do not call `PutBackUnasked` from the rewrite instead: it writes HEAD's text back and would destroy other workers' uncommitted edits."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/specs/rewrite-coordinator-spec.md:68
    summary: "Area names restart at <round>-area-01 in every plan, so a pilot's details file is overwritten by the round's, its contradicted comments never reach the operator, and the pilot's lead report makes `lym shuttle run` refuse the round's lead"
    fix: "In section 3 of `contracts/specs/rewrite-coordinator-spec.md`, give each lead and each checker files of their own: `.scratch/rewrite/<area>-<n>.md` for the report, in the command's `--output-file` too, and `.scratch/rewrite/<area>-<n>-check.md` for the details, where `<n>` is a number no earlier lead or checker of that area name had. Say why in one line: every plan of a round names its areas from 01 again, and `lym shuttle run` refuses an output file that exists. In the `run again` bullet, replace removing the lead's report with taking the next number. In the open-point bullet, say the fresh checker gets a details file of its own. In section 4, have the subagent read every details file under `.scratch/rewrite`, pilots included."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: contracts/specs/rewrite-coordinator-spec.md:125
    summary: "A checker may answer `commit` while a block still fails because its code changed; check never formats such a file and the answer names no failing block, so changed, unformatted code is committed unseen"
    fix: "In `## A checker` of `contracts/specs/rewrite-coordinator-spec.md`, add to step 4 that the checker puts back every change of code in a file `check` names with `more than comments and docstrings changed`, keeping the new comments. Add to step 7 that it does not answer `commit` while `check` gives that reason for a file, except where the formatter's own result is the cause; it names the file as a point it could not settle instead. Add that the answer names each block that still fails for any other reason."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:9
    summary: "The descriptions of `gate.format` still list two things it turns off, but it now turns off the formatting by `lym rewrite check` too"
    fix: "Add the formatting of a rewritten block's source files by `lym rewrite check` to each description, and change `false turns both off` to say all three: the comment at `internal/gateslot/template.yaml:9`, `internal/gateslot/doc.go:165-166`, the comment of `Format` at `internal/gateslot/config.go:61-63`, the comment of `formatKey` at `internal/gateslot/keynames.go:13`, and the `internal/sourceformat/` line at `docs/overview.md:499`."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/rewritecli/cli.go:360
    summary: "The check help says `notes` names what was left unformatted, but a file under `testdata` gets no note, a language with no declared formatter gets none, and a missing or failed program is noted without its files"
    fix: "In `formatterOf` in `internal/rewritecli/cli.go`, add one note for each passed file for which `sourceformat.UnderTestdata` is true, saying that it is a fixture no formatter rewrites and that only the lines the rewrite changed are to be set right by hand. In the check help, say that a note names a file, or the language when its formatter is missing or failed, and that a language the repository declares no formatter for gets no note. Keep the help within `maxLongBytes` in `cmd/lym/clitree_test.go`. In step 4 of `## A checker` in `contracts/specs/rewrite-coordinator-spec.md`, say that a note naming a language stands for the block's files of that language, and that a fixture is never formatted whole."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: contracts/specs/rewrite-coordinator-spec.md:53
    summary: "The pilot runs its areas as section 3 says but commits nothing, while section 3 starts the other leads only once the first area is committed and has `commit` answers committed at once"
    fix: "In section 2 of `contracts/specs/rewrite-coordinator-spec.md`, say what `commit nothing yet` changes in section 3: in a pilot the other leads start once the first area's checker has answered `commit`, and the areas answered `commit` are committed only when the operator approves the round."
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: contracts/specs/rewrite-coordinator-spec.md:83
    summary: "The subagent that settles the gate's findings edits rewritten files after their last check, and the text has nobody format or commit those edits"
    fix: "In section 4 of `contracts/specs/rewrite-coordinator-spec.md`, say that this subagent formats each source file it edited with its language's own tool, runs `lym gate test` again, commits nothing and answers in at most five lines with the files it changed, and that the coordinator then commits those files."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/stencils.go:768
    summary: "Doc comments still say a lead hands the worker and reviewer their rendered stencil, and that the coordinator spec is for the coordinator and leads alone"
    fix: "In `contracts/stencils/stencils.go`, call `RewriteTemplateWorker` (line 768) and `RewriteTemplateReviewer` (line 773) the full prompt of their agent and drop `which a lead hands it`. In `contracts/specs/specs.go:170`, name the checkers beside the coordinator and its leads."
---

The change does what the board entry asks for in Go, and nothing found blocks it.
The short prompts work: the opening line still finds the agent, and a prompt file nobody read fails the block.
The tier1 run of `internal/rewritecli` and `internal/rewriteengine` passed, 16 tests and no failure.
The weak spots are Rust layout, and steps of the coordinator text that lose information or let a failing block through.

### [MEDIUM] A removed comment leaves broken layout in Rust

**Location:** internal/rewriteengine/grammar.go#visit

**Issue:** I ran `rustfmt` on a call with one argument per line.
With a comment after the first argument it keeps the lines.
Without the comment it gives `call(first, second);`, with no trailing comma.
`visit` writes that comma into the code text, so `CommentsOnly` is false and `checkSourceFiles` puts the whole file back (`internal/rewriteengine/check.go:126`).
Every other layout repair in the file is lost with it.
The file is named in `notes`, but a checker that formats it by hand fails the block's next check, and step 4 tells it to undo such a formatting.
The change description admits the case; the board entry does not exempt it.

### [MEDIUM] rustfmt rewrites files outside the block

**Location:** internal/sourceformat/rustfmt.go#rustfmtRuns

**Issue:** Given only a crate's `lib.rs`, `rustfmt --check -v` also reported formatting its module `algo.rs`.
The other two callers of `Format` handle this with `PutBackUnasked`, but `formatterOf` keeps only the notes (`internal/rewritecli/cli.go:429`).
Leads run at the same time, so the module can belong to a worker that is editing it.
A module in no area stays dirty, and `lym fabric merge-in` then refuses the worktree.

### [MEDIUM] Reports and details files share names across plans

**Location:** contracts/specs/rewrite-coordinator-spec.md:68

**Issue:** `Divide` numbers areas from 01 in every plan, so a pilot and its round both have `short-area-01`.
The round's checker overwrites the pilot's `.scratch/rewrite/short-area-01-check.md`, and section 4 gathers the contradicted comments from those files alone.
A fresh checker started for an open point overwrites the first one's file the same way.
The pilot's lead report has the same clash, and `lym shuttle run` refuses an output file that already exists.

### [MEDIUM] An area with changed code can be committed

**Location:** contracts/specs/rewrite-coordinator-spec.md:125

**Issue:** Step 6 puts a block that still fails in the details file, and step 7 neither bars `commit` nor puts the failure in the answer.
The coordinator reads no report, so it commits the whole area.
`checkSourceFiles` does not format a file whose code changed, so such a file can go in with both changed code and broken layout.

### [LOW] `gate.format` is described as turning off two things

**Location:** internal/gateslot/template.yaml:9

**Issue:** `docs/languages.md` now says the key turns off three things.
The config template, three comments in `internal/gateslot` and `docs/overview.md:499` still list two.
An operator who sets the key to false is not told that rewritten files then go unformatted.

### [LOW] `notes` does not name everything left unformatted

**Location:** internal/rewritecli/cli.go:360

**Issue:** `sourceformat.Format` skips a file under `testdata` without a note, and `SelectFiles` does not leave such files out of a block.
A TypeScript file whose manifest declares no formatter is skipped silently too.
A missing or failed program gives a note such as `rust: rustfmt exited 1`, which names no file, while the checker is told to settle each file in the `notes`.

### [LOW] The pilot and section 3 disagree on when to commit

**Location:** contracts/specs/rewrite-coordinator-spec.md:53

**Issue:** A pilot with more than one area cannot follow both texts.
Section 2 says to commit nothing yet, and section 3 holds the other leads back until the first area is committed.

### [LOW] Fixes after the gate are neither formatted nor committed

**Location:** contracts/specs/rewrite-coordinator-spec.md:83

**Issue:** The subagent that settles what `lym gate test` shows works after every block's last check.
Its edits pass through no formatting, and no sentence says who commits them.

### [NIT] Doc comments describe the old hand-over

**Location:** contracts/stencils/stencils.go:768

**Issue:** The lead now hands over the short prompt, and the agent reads the rendered stencil from `prompt_file`.
`contracts/specs/specs.go:170` leaves out the checkers.

## Rejected

- The `divide` help dropped "divide prints the rate and where it came from" (code-affected-set): the help has a cap of 2000 bytes, the new `prompt_file` text needs the room, and the keys `rate` and `rate_from` say what they hold.
- An early return in the second loop of `checkSourceFiles` can leave later files unrestored (code-correctness): it needs an I/O failure on a file read a moment before, and the next check names any code change left behind.
