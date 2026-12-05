# The orch sets and lifts parked on the operator's word

`orch-can-park` · Task · bug, board, orch · running · Code-Burler-Review

## Seen (operator, 2026-12-05)

The operator told the orch to park the five python tasks until lym is language-agnostic enough.
The board refused: "the session ly:orch cannot park entry ... only the operator parks an entry or lifts a park" (`internal/boardengine/park.go`).
So the operator had to type the board writes by hand, which takes away much of the point of `parked`:
the operator decides in chat, and the orch is the one who writes the board.

## Idea

Let the orch strands, `orch` and the numbered orch roles, set and lift `parked`, on the operator's word, as they write every other board field.
Keep the refusal for every other session: run agents, the triage agent, the intake agent and the dobby.
The full-autonomy release pass still skips a parked entry, so a park the orch sets holds against its own later releases.
The orch's texts and the board skills say the orch parks and lifts only on the operator's word.
