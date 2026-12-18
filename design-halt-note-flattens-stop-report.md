# Keep a halt note's stop report intact and let loom validate-description run from any worktree folder

`halt-note-flattens-stop-report` · Task · bug, friction, loom, cwd · running · Code-Burler-Review

Two fixes in `internal/loomcli`, with the halt note's package beside it.

## Halt note keeps an agent's stop report intact

Imported from [issue #503](https://github.com/Knatte18/loomyard/issues/503).

A run halted `blocked` with anomaly `escalation-to-human` after the agent handed back a long multi-section markdown stop report.
The `loom-halt.md` note quotes that report as one single line inside the fenced reason block:
newlines are gone, so headings, tables and lists run together.
The yaml fence inside the report also sits inside the note's own fence, so the note's fence structure is unreliable.
The reasons of other halts (a gate failure, a decision halt) are already one line.

When a halt reason comes from an agent's own report, write it to the note with its line breaks kept.
Use a fence longer than any fence inside the report, or put the report in a separate file the note links to.
Find where the reason loses its newlines (`internal/loomcli/halt.go`, `internal/haltnote/haltnote.go`) and fix it there;
the note's reader must still parse a reason with line breaks.

## `lym loom validate-description` runs from any folder of the worktree

Imported from [issue #502](https://github.com/Knatte18/loomyard/issues/502).

An agent changed into a subfolder of its worktree and the shell stayed there.
`lym loom validate-description` then refused to run, and ran only through `env -C <anchor>`,
the anchor being the folder the task's solution lives in.
Other lym verbs resolve the task from the worktree, so this verb is the odd one out.

Make `lym loom validate-description` find the anchor from any folder inside the worktree.
When it must keep refusing, make the refusal name the folder it expects and the `env -C` way forward.
