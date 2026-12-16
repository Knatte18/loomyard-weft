# Type an injected line under its sender's name

A text inject was typed into the receiver's pane exactly as its sender wrote it.
A caller that creel could not place, `EXTERNAL`, could so put a line into an orch's pane that read as the operator's own typing.
An orch took such a line for the operator's and recorded decisions on it.

Creel now types a text inject as `[creel] inject #<id> from "<sender>": <text>`.
The sender is the one creel resolved, so a text that claims another origin still opens with the real one.
The journal and `lym creel log` keep the text as it was sent.

## Design decisions

- **Every sender is named**, not only `EXTERNAL`: programs, orch strands and a strand that injects into its own pane too.
  The receiver then needs one rule, that an injected line is never the operator's typing.
- **No trust stamp beside the sender.**
  Mail carries one only when it comes from another hub or machine, and an inject into another hub or machine is refused.
  A caller from another hub's session that runs the verb in this hub is `EXTERNAL` here, as it is for mail.
- **The word `inject` sets the line apart from mail**, since an inject's id takes no reply.
- **A slash command with no argument is typed as it is**, such as `/clear`.
  A prefix would turn it into prose and it would never run, and it carries no words of its sender.
  Only the log names who sent it.
- **A slash command with an argument is typed under its sender and no longer runs.**
  Its argument is free text, which could otherwise reach the session with no sender.
  The commands creel queues by name, such as a compact with a focus, take another path and are unchanged.

The orch's role text now says how to weigh such a line, and that the word of `EXTERNAL` is never the operator's.

## Merge danger

**Door:** two-way
**Blast radius:** creel
