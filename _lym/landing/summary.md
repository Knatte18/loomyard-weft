# At full autonomy, a tackler hand-back goes to the arbiter first

At full autonomy a tackler's own hand-back now reaches the arbiter before it is handed on to the stop's usual taker.
The arbiter takes the tackler's recommended option, or a better one of its own, where the call keeps the change within its goal and recorded decisions.
It records the call with `lym loom decision add --by arbiter` and resumes the run, so a hand-back inside that scope settles without a hand-on.
It hands the stop on for a scope change, a call that needs an action no run agent can take, or a call that needs the view across runs.
A hand-on's question ends with the tackler's own question, so whoever takes the stop still reads the options the tackler named.
The same holds when the arbiter is refused or fails to spawn.
No fresh writer retry is added: a writer row blocked with an unnamed class still goes to the tackler first, as before.

The tackler's hand-back question now names one recommended option first, with why, so one answer settles the stop.

## Design

- The settlement table gains a row, `ActionTacklerHandBack` in `internal/stopclass`: lym takes the call at `full`, and none does at `off` or `halts`.
  `arbiterstop.Eligibility` and the driver both ask `stopclass.Decide` for it, and no Go outside `stopclass` compares a level.
- The routing is opt-in per recipe through `ArbiterSeam.TakesHandBack`, set only by `loomArbiterSeam`.
  A recipe's seam that leaves it unset keeps a hand-back handed on at every level, as the batten driver does.
- Only a hand-back the tackler's verdict made goes to the arbiter.
  A hand-back the call made itself, as on a timeout or a spent spawn budget, is handed on as before.
- `ArbiterSeam.Judge` takes an `ArbiterRequest` in place of three path arguments, and the request gains `HandBackPath`, the tackler's verdict file.
  `shedarbiter.Input`, `PromptInput` and the stencil's `{{.tackler_hand_back}}` marker carry it through to the prompt.
  `arbiterstop.CheckStop` gains a parameter marking the hand-back, and `internal/battencli` follows the new `Judge` signature.
  `arbitrate` and its notice code moved from `drive.go` to a new `internal/sheddriver/arbitrate.go`, unchanged apart from the hand-back handling.
- The arbiter stencil gains a section for the hand-back.
  There the arbiter may take a choice the entry leaves open, which its general rule for handing on otherwise forbids; the rule names that exception.
- The call is recorded as the driver's settle record, outcome "arbiter resume of the tackler's hand-back".
  This change adds no hub event for it.
- `docs/overview.md` carries the new table row and a paragraph on the routing.

## To check by hand

- The arbiter stencil states the hand-back exception in two places, the new section and the "When you hand on" rule, and the two should read as one rule.
  A reviewer should confirm they do not contradict each other.
- A recipe whose seam does not set `TakesHandBack` keeps a hand-back handed on even at full.
  A test pins this; confirm that is the wanted default for any recipe added later.
- The hub event with the arbiter as actor, which a settled hand-back should leave, is not written here; confirm it is wanted as a follow-up.

## Merge danger

**Door:** two-way
**Blast radius:** arbiter
