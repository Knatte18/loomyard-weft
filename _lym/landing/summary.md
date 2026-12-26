# Refuse importing an issue edited after the operator vetted it

`lym board intake import` bound a vetting only to the number of comments the operator read,
so a title, body or comment edited afterwards was imported as vetted.
An import of an untrusted issue with `vetted_comments` is now refused when such a text changed
since the operator can have read it, and the refusal names each changed text and when it changed.
A deleted comment counts as a change when GitHub's timeline lists the deletion.

The operator types nothing new.
The time a reading counts from is when the issue was first named as waiting for vetting,
so an edit made between that naming and the reading is refused too.

After a refusal for an edit, the operator reads the issue again:

- The operator's own import then counts edits from that refusal, with the same payload as before.
- An agent session stays refused until its payload also carries `reread_since`,
  set to the time the refusal printed.
  Without it, an agent repeating the same command would take the unread text in.

## Design

- The edit times come from GitHub's GraphQL API (`internal/hubissues/issueedits.go`).
  A failed read refuses the import and writes nothing.
- The naming and refusal times are GitHub's, kept in `.lym/beam/intake-waiting.json` in the prime.
  It is a cache: while an issue has no time recorded, an import refuses every edit of it.
  The next naming of the issue records a new time, so after a lost record the operator reads each waiting issue again.
  A file that does not decode has to be deleted, and the error says so.
- A timed intake start records no time for an issue that `named_waiting` already holds,
  since the operator may have read it earlier.

`docs/security.md` keeps the item under Open risks, rewritten to what is left.
An edit still passes as vetted when the operator's last reading predates the time judged against,
or when `reread_since`, or the operator's own repeated import after an agent's refusal,
is used without a new reading.

## To check

- An issue named earlier but missing from the waiting record, such as one named before this change:
  check that a timed start records no time for it (`intakeStart` in `internal/boardcli/intakestart.go`).
  Any other naming, such as a start without it in `named_waiting`, an unvetted import or an intake agent's read,
  does record the current time, so an earlier reading by the operator does not count from then on.
- `TestRepo_ReadsRealGitHub` in `internal/hubissues` was extended to read an issue's edits and was not run.
  It needs the network: `LYM_TEST_TIER=4 go test -run TestRepo_ReadsRealGitHub ./internal/hubissues`.

## Merge danger

**Door:** two-way
**Blast radius:** intake
