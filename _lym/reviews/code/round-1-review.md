---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/intake.go:557
    summary: "A refusal for an edit clears itself, so an agent session that repeats the identical import takes the unread edited text in as vetted"
    fix: "Make a repeated import from an agent session stay refused until it shows that the operator read the issue again. (1) In internal/intakeagent/waitingrecord.go keep `ReadableSince` where the naming set it, and record the refusal apart, in a second map such as `RefusedAt map[int]time.Time` with json key `refused_at`, replacing `RestartReading`. Write it only for a refusal that names edits, and move a standing time only when a named edit is at or after it, so a blind repeat does not move the time the orch was given. (2) In `intakeImport` (internal/boardcli/intake.go) judge the edits against the refusal's time only when `caller.strandName` is empty, which is the operator at a terminal, or when the payload carries a new optional key, such as `reread_since`, equal to the recorded refusal time. Otherwise judge them against `ReadableSince`, so the same payload is refused again with the same edits named. The operator then types nothing new, and the orch copies the key from the refusal. (3) Declare the key in `intakeImportPayload` and in the `Use` line and help of the import command (payload_test.go and help_test.go compare these), and have the refusal of an agent session print the key with its value in its way forward. (4) Bring contracts/specs/board-intake-spec.md, internal/boardcli/doc.go, internal/intakeagent/doc.go, docs/overview.md and the Edits after vetting item of docs/security.md in line. What is left there is an orch that passes the key with no new reading. (5) In TestIntakeFlow add a row that runs `importEdited` twice with `caller.strandName` set to an orch's name, such as `ly:orch`, and expects a refusal, and a row that passes the key and imports. The row EditReadAgainAfterTheRefusalImports runs as the operator, with no strand name, and stays. Unverified: that no other test pins the list of import keys."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/intakestart.go:222
    summary: "A timed start records an issue named earlier but missing from the waiting record as first named now, so an edit made since the operator read it passes"
    fix: "In `intakeStart` (internal/boardcli/intakestart.go) collect the numbers to record apart from `untrustedOpen`, and leave out each untrusted issue that `leave.NamedWaiting` holds. An issue recorded earlier keeps its time either way, and one with no recorded time stays absent, so `ReadableSince` is zero and its edits are refused. Keep `untrustedOpen` whole, since the flood threshold and summary count from it. Correct the docstring line saying that every untrusted open issue, left-out ones included, is recorded. Add a TestIntakeFlow row through `editedRefused` with a zero `namedAt` and the run `inTurn(startRun(t, intakeLeaveOut{NamedWaiting: []int{19}}), importEdited)`, expecting the title among the named edits."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/boardengine/intake.go:141
    summary: "The refusal of an unvetted import starts the time a reading counts from, yet does not say that an earlier reading does not count"
    fix: "In `WaitsForVetting` (internal/boardengine/intake.go) extend the way forward so it says that a reading from before the issue was first named as waiting does not count, and that the operator reads the issue as it now stands before the import. Keep the texts the tests match: \"vetted_comments\" in quotes and report it `waiting` with its backticks."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/intakestart.go:134
    summary: "A waiting record that does not decode blocks every start with an untrusted issue and every vetted import, and the way forward, a retry, can never work"
    fix: "In `nameWaiting` (internal/boardcli/intakestart.go) and in the `ReadableSince` error of `editsSinceReading` (internal/boardcli/intake.go) name the record's path. When the error wraps `state.ErrDecode`, which `state.ReadJSON` and `state.UpdateJSON` return for a malformed file, say as the way forward to delete that file and retry, and that every edit of a waiting issue is then refused once. Keep retry for any other error. Add no test."
  - id: F5
    severity: LOW
    class: scope
    origin: handler
    location: internal/boardcli/intake_test.go:134
    summary: "No test holds that a vetted import whose edit read fails is refused and writes nothing, which is the failure that would let unread text through"
    fix: "Add a row to TestIntakeFlow, and no new test function: a vetted import of an outsider's issue whose edit read GitHub answers with an error, expecting exit 1, no mutation, no board write and an error containing `were not read`. PATTERN-test-stand-ins wants a recorded failure, so record GitHub's answer to `issueEditsQuery` for an issue number that does not exist as a third file in internal/testkit/issuerec/testdata, name its source in the README there, and serve it from the `/graphql` branch of `fakeInbox.handle` through a field of `fakeIssue`. On 2026-12-26 GitHub answered such a query for cli/cli issue 99999999 with a null issue and one error of type NOT_FOUND."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:329
    summary: "The package lines of internal/hubissues and internal/intakeagent leave out the edit times and the waiting record"
    fix: "In docs/overview.md add to the `internal/hubissues/` line that it reads when each text of an issue was last edited, and to the `internal/intakeagent/` line that it keeps the record of the issues waiting for vetting."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubissues/hubissues_realgithub_test.go:1
    summary: "The file header says the file reads pull requests of one public repository, while the test now also reads the edits of an issue in cli/cli"
    fix: "In the header of internal/hubissues/hubissues_realgithub_test.go add that it also reads the edits of one issue of the public repository cli/cli and compares them with the recording."
---

# Code review, round 1

I reviewed `git diff 3869e0bd5bf08c3e2556979d61d13a73f31fdd08..HEAD`, which is the one commit `a238222db`, against the board entry in the decision record.
The record has no added entries and no rulings.

What I ran:

- `lym gate test` over `internal/boardcli`, `internal/boardengine`, `internal/hubissues`, `internal/intakeagent` and `internal/hubgeom`: `tier0` passed, with 1787 tests passed, 0 failed and 17 skipped.
- The query of `issueedits.go`, sent to GitHub for `cli/cli` issue 68: the answer equals `edited.json` byte for byte, bar the file's final newline.
- The same query for an issue that does not exist: a null issue with a `NOT_FOUND` error, which the code refuses.
- A REST read of an issue: the answer carries a `Date` header.

I did not run `TestRepo_ReadsRealGitHub`.

The focus questions, settled:

1. **Refusal restarting the time:** a second import with no new reading passes unread text. This is F1. A restart after a mistyped count loses no edit silently for an untrusted issue, since that refusal also names every edit found.
2. **Where the time comes from:** the agent's reads, the start and the unvetted import all record one. A time recorded without the operator being told is normally earlier than the reading, so it only refuses more. The exception is an issue named before any record held it, which is F2. The unvetted import's own text is F3.
3. **Cases that skip the edit check:** not a defect. The board refuses `vetted_comments` from an intake strand, answers an unvetted issue with `WaitsForVetting`, and refuses a pull request before the vetting check. An issue read as trusted needs no vetting.
4. **Coverage of `IssueEdits`:** the title, the body, edited comments and listed deletions are read, comments page by page. GraphQL errors, partial data beside errors and a null issue all refuse. A deletion GitHub does not list is named under Open risks.
5. **Clock and order:** not a defect. The time comes from the first of the reads, so an edit that falls between them counts as later. An edit in the same second is refused, and a missing date makes every edit refused.
6. **Tests:** the refusal, the retry and the missing record are exercised. The failed edit read is not, which is F5. The README's claims hold for `edited.json`.

### [BLOCKING] A repeated import passes the edit it was just refused for

**Location:** internal/boardcli/intake.go:557

**Issue:** Take an issue named at 10:00, read by the operator at 10:05 and edited at 10:10.
An import at 10:15 with the right count is refused, and `RestartReading` moves the recorded time to 10:15.
The identical import at 10:16 finds no edit at or after 10:15 and writes the edited text as vetted, though the operator never read it.
The board entry asks to refuse an edit later than the operator's reading, "as a new comment is refused now".
The refusal for a new comment holds for as long as the payload is the same, and this one holds once.
Only a rule in `contracts/specs/board-intake-spec.md` stops an orch from repeating the call, and `docs/security.md` expects agents to make mistakes.
The Open risks item does not name this case either.
The row `EditReadAgainAfterTheRefusalImports` runs the same payload twice and expects the import.

### [MEDIUM] An issue named before the record existed counts as named now

**Location:** internal/boardcli/intakestart.go:222

**Issue:** The autonomy module passes the issues it has already named in `named_waiting`, and the start leaves them out without naming them again.
`untrustedOpen` still holds them, so `NameWaiting` gives one with no recorded time the time of this start.
On a hub where an issue already waits when this build is installed, the first timed start therefore records a time that may be later than the operator's reading.
An edit made between that reading and the start then passes, and nobody is told to read again.
The same happens after the waiting record is lost while the module's memory stands.
`internal/boardcli/doc.go` says that every edit is refused once when no time is recorded, which this start undoes.

### [LOW] The unvetted refusal does not say that an earlier reading does not count

**Location:** internal/boardengine/intake.go:141

**Issue:** An unvetted import records the issue as named, and its refusal asks for the number of comments the operator read.
An operator at a terminal who read the issue earlier will give that number, and an edit from between that reading and the refusal passes.
Only the orch's section of the intake rules says that such a reading does not count.

### [LOW] A malformed waiting record cannot be recovered by the way forward given

**Location:** internal/boardcli/intakestart.go:134

**Issue:** `state.UpdateJSON` leaves a file that does not decode as it is, so each retry fails the same way.
The record is a cache, and the code is safe without it, so deleting the file is the step that works.
Writes are atomic, so it takes outside damage to get there.

### [LOW] The failed edit read has no test on the import path

**Location:** internal/boardcli/intake_test.go:134

**Issue:** If the error of `IssueEdits` were dropped, an edited text would be imported as vetted, and no test would fail.
`TestCalls_TokenNotResolvable` reaches only the token error, inside `internal/hubissues`.
The broad test to extend is `TestIntakeFlow`.

### [LOW] The overview's package lines are stale

**Location:** docs/overview.md:329

**Issue:** The line for `internal/hubissues` names only listing, reading, commenting, closing and the trust verdict.
The line for `internal/intakeagent` names only the record of the strand and its issues.
Both packages now do more.

### [NIT] The header of the real GitHub test names one repository

**Location:** internal/hubissues/hubissues_realgithub_test.go:1

**Issue:** The header speaks of pull requests of one public repository, and the test now also reads an issue's edits from `cli/cli`.

## Rejected

- Comment deletions are outside the entry (lens:code-scope): a comment deleted and replaced keeps the count and is a changed text, so reading deletions serves the entry's purpose.
- A vetted import of an already recorded issue fails when the edit read fails (lens:code-correctness): the same no-op already failed when `ReadIssue` failed, nothing is written, and a retry works.
- `issuerec` is missing from `recordingKits` in `internal/gatecli/guardscan.go` (lens:code-affected-set): that list serves replays that show a change in what the code sends, and this replay ignores the query. `promptrec` and `kdekit` are not listed either.
- No `Root-Cause:` trailer (handler): the entry closes a known limit of the vetting and is labelled an enhancement, so it asks for no bug fix.
