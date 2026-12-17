# Intake trusts the operator's other GitHub accounts listed in hub config

Intake trusted only the GitHub account of the hub's token,
so an issue the operator filed from a second account waited for vetting as if an outsider wrote it.

The new hub-wide key `board.intake_trusted_logins` lists further GitHub logins intake trusts, and is empty in the template.
An issue whose author and commenters are all the token's account or a listed login is imported with no vetting.
One comment by any other account still makes the whole issue wait.

## How it works

- `hubissues.Open` and `hubissues.New` take the trusted logins, and the trust verdict of `ReadIssue` and `ReadOpenIssues` accepts them.
  A caller that passes none gets the old verdict.
- A listed login matches in any letter case, as GitHub reads logins.
  An author GitHub does not name is never trusted, even beside a blank entry in the list.
- The `lym board intake` verbs pass the list from the config they load.
  The prime's dobby reads it at each listing, so a changed list applies with no daemon restart.

## Design decisions

- **Only the operator sets the key.**
  `lym config board --set` and `--unset` of it are refused from every agent session, the hub orch's included, and from any process inside a tent.
  The existing hub-wide write guard lets the orch through, so this is a check of its own.
  Like the neighbouring guards it reads the marks in the environment: it stops a mistaken write, not a determined agent.
  An editor save is not checked, since it needs a terminal that agents do not hold.
- **The key is in the Guard category**, so the local and machine layers cannot set it.
- **The settlement table's `vet-issue` row now covers the key.**
  That row is the operator's at every autonomy level and takes no override.
  Without it, the row for other hub-wide keys would have given the write to the orch at level full.
- The refusal of an unvetted issue, the help texts, the orch's intake role, the board skill and the overview name the key.

## Tests

The trust verdict's table test gains rows for a listed login in another letter case,
an outsider's comment on a listed account's issue, and an unnamed author beside a blank entry.
The config guard's table gains a refused write by the orch and an allowed write by the operator.

`internal/boardcli`'s `TestCLI` now seeds its boards with one `upsert-batch` instead of one `upsert` per entry.
Its lookup, render-failure and account cases share a board instead of rebuilding one per row.
The aim is fewer command runs in a package near its CPU allowance; every case is kept.

## Merge danger

**Door:** two-way
**Blast radius:** intake
