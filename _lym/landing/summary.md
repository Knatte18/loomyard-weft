# At full autonomy the arbiter takes a tackler's hand-back first

A stop the tackler hands back as a scope or design choice used to wake the run's parent every time.
At `full` autonomy the arbiter now takes that call first.
It takes the tackler's recommended option, or its own, where the call stays within the entry's goal and decision record.
It records the call with `lym loom decision add --by arbiter` and resumes the run.
At `off` and `halts`, and for batten runs, a hand-back goes to the parent as before.

## What changes

- **Settlement table.**
  A new action row, `tackler-hand-back`, answers `lym` at `full` and `none` at `off` and `halts`.
  A level that does not read answers as `off`.
  The orch's autonomy table and the copy in `docs/overview.md` carry the row.
- **Driver** (`internal/sheddriver`).
  When the tackler's own verdict is `hand-back`, the driver sends the stop to the arbiter if two things hold:
  the recipe's `ArbiterSeam.TakesHandBack` is set, and the table's row answers `lym` at the run's level.
  The stop report's rules name that route.
  `ArbiterSeam.Judge` now takes an `ArbiterRequest`, which carries the tackler's verdict file (`HandBackPath`) beside the case brief.
  If the arbiter hands the stop on or refuses it, the question for the parent ends with the tackler's question.
  The parent then still reads the tackler's options.
  A resume of a hand-back records the settle outcome `arbiter resume of the tackler's hand-back`.
- **Arbiter call** (`internal/shedarbiter`).
  `Input.HandBackPath` reaches eligibility and the prompt's new `tackler_hand_back` marker.
- **Eligibility** (`internal/arbiterstop`).
  `CheckStop` takes a `handBack` flag, and `Stop.TacklerHandBack` carries it.
  `Eligibility` refuses a loom hand-back unless the table gives `lym` that call at the stop's level.
  An admitted hand-back then meets the existing rules.
  A refusal ends with the usual way forward to the run's parent.
- **Wiring.**
  The loom driver's arbiter seam sets `TakesHandBack`.
  Batten's seam does not, so batten runs keep handing back to the parent.
- **Stencils.**
  `shed-template-tackler.md` now asks the hand-back question to name the options, with the recommended one first and why.
  `loom-template-arbiter.md` names the tackler's verdict file and gains `## A tackler's hand-back`.
  That section has the arbiter check the tackler's facts and decide within the entry's goal and record.
  It then records the call and resumes with a `goto` to the stopped row.
  It hands on for a scope change, an action no run agent can take, an unreadable input or a refused verb.
  It also hands on for a call that needs the view across runs: overlapping work, the start queue or release order, or account pacing.
  A hand-on repeats the options, with its own recommendation first.

## Design decisions

- **Only the tackler's own hand-back is routed.**
  The tackler call can make a hand-back itself, on a timeout, a dead session or an unreadable verdict.
  Such a hand-back carries no options to choose from, so it still goes to the parent.
- **No fresh writer retry is added** for a writer row blocked with no named class.
  The tackler already takes such a stop first, and its hand-back is a scope choice that a fresh writer would ask again.
- **The driver asks the table itself** through `stopclass.Decide`, as it already does for the held accept.
  It does not ask `arbiterstop`, which it cannot import.
  `arbiterstop` asks the same row at the stop's level, so a hand-back sent at the wrong level is refused, never judged.
- **No new event code.**
  The arbiter's `decision add` records a `lym-settle` event with the arbiter as actor.
  So does its resume, through the driver's settle record.
  The new settle outcome text marks a resume that settled a tackler's hand-back.
- **`drive.go` is split.**
  The file is on the file-length ratchet and may only shrink.
  The driver's arbiter side moves unchanged into `internal/sheddriver/arbitrate.go`: the seam types, `arbitrate` and the outcome notice.
  The ratchet entry for `drive.go` drops from 1374 to 1214.

## Tests

- `TestGoDriver_Settle` gains rows for a hand-back at `full`.
  An arbiter resume steps with its attempt.
  An arbiter hand-on asks the parent both questions, and so does an arbiter refusal.
  A hand-back the tackler call made itself, or one at `halts`, goes to the parent with no arbiter call.
- `TestCheckStop_TacklerHandBack` pins that a hand-back is eligible at `full` and refused at `halts` and `off`.
- `TestDecide_ActionRows` pins the new row, and `TestPrompt` pins the new marker, `none` included.

## Merge danger

**Door:** two-way
**Blast radius:** arbiter
