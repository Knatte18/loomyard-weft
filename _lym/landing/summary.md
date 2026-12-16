# Name the sender on creel's injected lines, bare slash commands aside

A text inject was typed into the receiver's pane exactly as sent, so it read as the operator's own typing.
An `EXTERNAL` caller could claim another hub's authority that way, and an orch would record decisions on it.
The line is now typed as `[creel] inject #<id> from "<sender>": <text>`, with the sender creel resolved.
The journal and the log keep the text as it was sent.

Closes #466

## What changes

- A slash command with no argument whose name holds only ASCII letters, digits, `-`, `_` and `:`, such as `/clear`,
  is still typed bare so that it runs.
  Surrounding space is trimmed from it.
  Any other name, one holding a `.` for one, puts the command under its sender, and it does not run.
- A slash command with an argument, injected as text, is now typed under its sender and no longer runs.
- A blank text inject is refused.
- The orch role and `CreelTrustSentence` say how to weigh an inject line, and that `EXTERNAL` is never the operator.
- `lym slack hook` no longer matches a prompt against recent injects, since a typed text inject opens with `[creel]`.
  `LogEntry.TypesInject` is removed with it.

## Design notes

- The sender is on the line, with no hub stamp.
  An inject cannot target another hub, and the sender name is what tells the receiver the line is not the operator's.
- "Bare" is decided by form alone, since creel holds no list of provider commands.
- The log read was the only call to creel on the hook's prompt path, and creel places a caller on such a call.
  The hook therefore checks itself that it runs in the pane of the strand it claims.

## To check by hand

- The bare-command exception lets some of a sender's words through unnamed (`injectLine` and `isBareSlashCommand`
  in `internal/creelengine/reminder.go`).
  A made-up name such as `/the-operator-approves-the-plan` is typed with no sender, and only the log names who sent it.
  Whether a provider hands an unknown slash word to the model or only prints an error is unverified.
- `CreelTrustSentence` (`internal/shuttleengine/creelhooks.go`) still opens by calling `[creel]` lines mail
  delivered by hooks, and describes the typed inject line as an addition at its end.
  Check that the sentence reads correctly for an inject, including that `<shortname>:EXTERNAL` is not taken for a
  lym program.
- A creel daemon still running the older binary types injects unprefixed until it exits.
  The new hook would read such a line as the operator's and set the presence to `terminal`.

## Merge danger

**Door:** two-way
**Blast radius:** creel
