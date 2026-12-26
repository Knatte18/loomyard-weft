# End the asking state when the call that asked ends

A Claude session read as asking from the moment a permission dialog opened until its turn ended.
An agent that worked on after the dialog, whether it was allowed, denied or timed out, was therefore taken for one that waits on a person.
The session state now stops reading asking once the call that raised the dialog has ended.

## What changes

- Claude's `PostToolUse` and `PostToolUseFailure` hooks end the ask of the one call they name.
  `PostToolBatch` ends every ask of its agent, since a denied call reaches neither of the other two.
- The end is written to the run's events file as a short record by a new hidden verb, `hook-ask-end`,
  and read back as a new session signal, `SessionSignalAskEnd`.
- The verb starts only while the marker file `open-ask` stands in the run directory.
  The hooks that can raise an ask create it, so an ordinary tool call costs one file test and no process.
- An ask names its agent and its call.
  A session with several open asks reads asking until the last of them has ended.
- When the asks end, the session reads as a running turn again,
  or as its last turn end when a background subagent raised the ask after that turn end.
- A question the agent asks through `AskUserQuestion` in an interactive session ends the same way.

## Design decisions

- An ask does not end on the agent's next `PreToolUse`.
  Another call of the same batch can start while the dialog still stands, and the state would then hide a waiting dialog.
  `PostToolBatch` fires before the agent's next model request, so the ask still ends before the next call of a later batch.
- No hook fires at the moment a dialog is approved.
  An approved call that runs for long therefore reads asking until the call itself ends.
- A notification that names no call counts as a second notice of an ask that is already open.
  When it stands alone, it ends with its agent's batch.
- Codex sessions keep their old reading: their launch line cannot raise a permission dialog.

## Checks

`TestSmokeTurnsHookCapture` was extended with a denied write and run once against a real Claude session, and the test passed.
In that run `PostToolBatch` fired after the denial, and the raw hook input of the approved and of the denied call each ended its ask.
The denial came from a hook, not from a dialog that timed out.
The package's run was still reported as failed, because a background mail daemon of the test's hub was alive when the package ended.
It had exited shortly after.
Whether that also happens without this change was not checked.

The recorded `hook-capture` corpus case was not replaced with this run's recording.

No new top-level test function was added.
The new cases are rows in `TestSessionFold` and `TestHookCommands_RunUnderTheirShell`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
