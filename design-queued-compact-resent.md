# A queued session command is resent and runs twice

`queued-compact-resent` · Task · bug, shuttle, creel, claude · running · Code-Burler-Review

## Seen

On 2026-12-13 at 13:40 the orch cycle pasted `/compact <focus>` into `ly:orch` while a background command's completion had just started a turn.
Claude Code queued the paste ("Queued · ctrl+x ctrl+s to send now") and ran it once that turn ended.
Shuttle saw a turn start after the paste and reported to creel that the command "reached the agent as a prompt and did not run".
creel then delivered the same compact again, so the session got a second `/compact` straight after the first had finished.
The operator interrupted the second; it would only have cost a full compact for nothing.

The creel daemon log of the Bolt holds the failure line, receiver `ly:orch`, trace `04146304fe253445`.

## Idea

A slash command Claude Code shows as queued has not failed: it runs when the turn ends.
Shuttle's check after the paste should tell a queued command apart from one taken as a prompt,
and on a queued one wait for it to run, read through `CompactedSince` for a compact, instead of failing the delivery.
A resend of a session command should first check whether the earlier one took effect,
so a compact, clear or skill load is never run twice.
