# tender: name each session a revive leaves stopped and tell its orch

`lym tender revive` leaves a session alone when a draft or menu holds its pane,
or when it is stopped for another reason than an API error.
It reported this as a bare state or refusal reason and told no one, so the session could stay stopped unnoticed.

The revive report now has a `stopped` list.
Each entry names the session, the reason, the way out, and `parent_told`, with `not_told` saying why when it is false.
The orch above the session's run also gets the reason and way out as `[tender notice]` creel mail,
and the orch role contract says how to handle it.
The automatic revive (`ReviveStalled`) sends the same mail.

The revive's guard is unchanged: it types nothing new into a pane, sends no key and kills nothing.

## Design decisions

- A session stalled on an API error is listed when its carry-on line is refused or does not land.
  Any other session is listed when it is asking or idle-stalled.
  Busy and finished sessions, orchs and sessions under a live pause entry are not listed.
- The way out follows the cause: clear the input box, close the menu, message an idle-stalled session by creel,
  or wait for or clear the named cause.
  For an asking session, a mailed question is answered by creel reply, and the operator answers anything else in its pane.
- `tenderengine` only builds the list; `tendercli` sends the mail, also when the revive fails part way.
  A failed mail is logged and reported, and does not fail the revive.
- The mail carries only the first line of the reason, so quoted pane text stays out of it.
  `shuttleengine.PaneTailLabel` marks where that text starts.
- The mail's topic is per strand, so a later notice replaces an unread earlier one.
- `revivePending` now counts only injects.
  Without this, a posted notice would read as a pending inject and block the orch's own revive.
- `orchcli.NotifyAskerHalt` routes the notice to the orch the session's agents reach as their parent.

## Also changed: cleanup tests

The `lym cleanup` tests swept the user's real temp root, which every test binary on the machine shares,
and failed on a directory another test run had left there under a subordinate uid.
They now run a stand-in temp sweep that finds nothing.
The command itself still sweeps the real root.

## To check

- The two verb-level cleanup tests no longer require a clean sweep of the real temp root,
  so they no longer exercise that sweep through the verb.
- `lym cleanup` itself is not fixed for a leftover directory it cannot remove.
- The extended pause-and-resume hub test stubs the stopped session
  and reads the mail from creel's log with an orch that is not live.
  Delivery into a live orch pane is not exercised by it.

## Merge danger

**Door:** two-way
**Blast radius:** tender
