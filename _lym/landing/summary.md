# Intake agent, issue author trust, and a board guard for its strand

Issue intake gets its own agent: `lym board intake start` opens one cold session in its own window that takes every open issue of the hub's repository to one of four outcomes.
The board now bounds that session's writes to those outcomes, and marks every entry whose text an outsider wrote.

## What changes

- **Issue authors and trust (`internal/hubissues`, `internal/githubclient`).**
  Each issue and comment carries its author's login.
  `githubclient.Login` reads the token's own login from GitHub's authenticated-user endpoint.
  `Repo.ReadIssue` and `Repo.ReadOpenIssues` return each issue with its comments and a verdict from that one fresh read.
  An issue is untrusted when the issue or any comment has an author other than the token's login, and an author GitHub does not name counts as other.
- **The intake agent (`internal/intakeagent`, new).**
  `Start` launches the agent through shuttle in the role `intake`, with its own stencil `beam-template-intake`, one report file,
  the nearest live orch as parent, and a 30-minute limit that `Deadline` moves later by the strand's usage-limit waits.
  The agent's record lives at the prime's `.lym/beam/intake.json`, named in `internal/lymdirs` and written under its lock.
  It holds the strand GUID, the full agent name, the start time, the report path, the starter, and the issues with their untrusted flags.
  A start is refused while the record names a live strand.
  `RecordVerdicts` writes a read's verdicts into the record, and a flag once set stays set.
  `Conclude` clears the record, stops the strand and reads the report, reporting whether it ends with `done`.
  The role gets an `agents.yaml` entry, so every engine launches it with the same skills, guards and directives.
- **The stencil and the orch's part.**
  The intake stencil carries the four outcomes and their conditions.
  It imports a fold the board refuses as a new note, and it ends the report with a `done` line and no message.
  `contracts/orchrole/role-intake.md` keeps only the orch's part: run `lym board intake start` when the operator asks, and handle the `failed` lines of the report it is given.
- **`lym board intake start` (`internal/boardcli`).**
  The verb starts the agent over every open issue no entry records.
  It is refused while the record names a live strand, naming it.
  Off the machine that owns the prime it is refused too, naming that machine and the prime's orch there.
- **The intake-strand guard (`internal/boardengine/intakeguard.go`).**
  A board built for a session of the intake role reads the record through the new `Config.IntakeListing`.
  The write section then judges the write's net change beside the task-creation check, and three changes pass:
  - a new note naming only issues of the listing;
  - a label-only change that adds module labels to a note;
  - an import of a listed issue as a new note or a fold into a note.

  Everything else is refused, and so is every write once the record no longer names the strand, which names the strand's end as the way forward.
  The refused writes include a task creation, a promotion, a release, a status change, a removal, a merge, a rename, a fold into a task and an added type label.
  A creation or type-label refusal names a new note; a refused fold names an import of the issue as a new note.
  `retrocli` opens its board the same way, so the strand cannot file a task through `lym retro` either.
- **Strand reads before text.**
  From the intake strand, `intake list` prints only the listing.
  `intake import` and `intake close` take only a listed issue, and an unlisted one is refused before GitHub is read.
  Each read writes its verdicts into the record before any issue text prints or the board is written,
  and a read whose verdict write fails prints nothing and writes nothing.
- **The `outsider_text` mark.**
  Entries gain `outsider_text`.
  `intake import`, from any caller, sets it from the same read that fetched the text it writes, passed in as `ImportRequest.Untrusted`.
  A read that fails refuses the import, naming a retry.
  Every entry an intake strand writes gets the mark while its listing holds an untrusted issue.
  A merge sets it on the kept entry when any merged entry carries it.
  No payload sets it, since it is not an upsert key, and no write clears it.
  The replay's field table merges it as sticky, and an add clash carries it onto origin's entry.

## Design decisions

- `boardengine` reads the record through a `Config` function that `boardcli` and `retrocli` fill for a session of the intake role alone.
  The board's write section thus compares `Config.StrandName` with the record's agent name without importing shuttle.
- Every GitHub read runs before the board's write lock is taken, and its verdict is passed in, so no board write waits on GitHub.
- The guard reads the record under the board lock on each write, so a verdict a read wrote just before the write already marks it.
- An absent record refuses only an intake strand's writes, the one case where a strand outlived its conclusion.
  Every other session reads the board as before, so the record stays a cache a fresh machine starts without.
- `lym board intake start` does not wait on the agent's run, since the verb's process ends at once.
  Ending the agent at its deadline and concluding it is left to the caller of `Deadline` and `Conclude`.
  No daemon calls them yet.
- The guard trusts the strand name its caller passes, as the run-agent check does.
  It bounds an agent steered through these verbs, not a process that forges its name.

## Tests

- `internal/boardengine`: `TestIntakeStrandGuard` covers each passing write and each refusal with its way forward, a refused write leaving `board.json` byte-identical.
  `TestOutsiderTextMark` covers the import, strand and merge marks and the refused payload key,
  and a `TestFabricReplay` row keeps a commit's mark on a moved origin.
- `internal/boardcli`: a strand's `intake list --full` whose record cannot be written prints no issue text.
  An import after an outsider's late comment marks the note and the record, and an unlisted import or close is refused before any GitHub read.
- `internal/hubissues`: the trust verdict per author case and per issue of a mixed listing.
- `internal/intakeagent`: the launch spec and prompt, the live-strand refusal, sticky verdicts, the deadline and the conclusion.
- `internal/retrocli`: the intake strand files no task through retro.

## To check by hand

- The start verb's shuttle and reed wiring runs only against a live session, so no test drives it.
  Run `lym board intake start` once against a real hub.
- The new GitHub tests answer from hand-written servers, not recorded answers:
  `trustServer` in `internal/hubissues/hubissues_test.go` serves `/user` and author logins,
  and `fakeInbox` in `internal/boardcli/intake_test.go`, which the diff extends, does the same for the strand tests in `intakestrand_test.go`.
  `PATTERN-test-stand-ins` asks for recorded answers from the one GitHub stand-in, `internal/testkit/ghrec`,
  which records pull-request scenarios only.
  Decide whether to extend `ghrec` with the issue-read scenarios now or to leave these servers to the later sweep of the hand-written GitHub servers.

## Merge danger

**Door:** one-way
**Blast radius:** board
