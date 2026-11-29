# sheddriver: count refused attempts and unreadable stops once each

The Go driver records halt facts (`class`, `settle`, `halts_at_row`, `halt`) on every hand-back of a stop in the settlement table,
and `stopclass.Settle` reads the halt count at the row to decide who settles the stop.
Three hand-backs fell outside that: they recorded no facts, or counted a halt twice.
This change closes all three.

## What changes

- **A step that refuses the arbiter's attempt.**
  The refusal's envelope carries no loop object, so its stop key is empty, and the driver had already closed the stop the arbiter judged before the step.
  The hand-back therefore recorded no facts, its notice had no `settle:` stamp, and its settle record named no row.
  Now a step handed an attempt closes the open stop only once it took the attempt.
  A refusal is handed back at the stop the status shows, under the identity and class of the stop the arbiter judged.
  The stop report quotes the refusal's error.
  An unreadable status still hands back at the refusal's envelope.
- **A stop whose facts cannot be read.**
  `classOf` with no facts reads an awaiting stop as a wait by design, with no class, so the hand-back carried no class and no stamp.
  Now such a stop takes the `unnamed` class when it reads no class without its facts (`trackUnreadableFacts`).
  The class it reads without facts, or an escalation class a restarted driver took over, still holds.
- **Counting `Awaiting` entries.**
  `CountAtRow` counted an `Awaiting` entry only when a hand-back of a review or budget escalation named it.
  It now counts the entry once when a hand-back of any class a halt counts names it, so the unnamed awaiting stop above counts.
  A wait by design, which has no class, still counts nothing.
- **An unreadable stop record.**
  `openFoundStop` opened no identity at the stop found before the first step when `go-stop.json` could not be read.
  A resumed open attempt or a refused blocked start then opened a fresh identity,
  and a halt with no history entry counted twice: once under the identity its earlier settle records carry, and once under the new one.
  Now the found stop takes the identity, class and history index the newest settle record at its stop key carries, and the record is rewritten with it.
  It opens a new identity, with an `opened` settle record, only when no settle record names the stop, as it already did for a readable record with no open stop.
  When the settle records cannot be read either, it opens none, as before.

## Design decisions

- **No new stop class.**
  The settlement table's existing `unnamed` class, a stop no other class names, covers a stop whose facts cannot be read.
  `stopclass` is unchanged.
- **The identity is derived, not refused.**
  For the unreadable stop record, the run state still holds the identity in the settle records, so the driver takes it from there instead of refusing to open one.
  The newest settle record at the stop key wins.
  If a driver died between a re-step's settle record and the next stop's tracking, at the same stop key, the next stop is counted under the earlier one's identity.
  That window is narrow and needs an unreadable stop record as well.
- **Behaviour change in an existing test row.**
  "an unreadable record opens no identity at the stop it finds" (`TestGoDriver_BrokenHaltStores`) now expects the found stop to open an identity and count.
  With no settle record naming it, that stop was never counted, so the hand-back after the step reports `halts_at_row: 2`, not 1.

## Tests

- `TestGoDriver_RefusedArbiterAttemptKeepsTheEscalation` (new): an arbiter resume, then a refused attempt.
  The hand-back keeps the escalation's identity, records the facts on the stop record and the `Awaiting` entry, and is stamped.
  The halt count is 1.
- `TestGoDriver_HandBackClassOfAStop`: a row for an awaiting stop whose arbiter eligibility cannot be read.
- `TestGoDriver_BrokenHaltStores`: a row where an unreadable stop record takes the found stop's identity from its settle records at a refused blocked start, and the updated row above.
- `TestCountAtRow`: a row for an `Awaiting` entry handed back under the `unnamed` class.

Each new test or row fails on the code before this change.

## Merge danger

**Door:** one-way
**Blast radius:** shed

The door is one-way because the driver now writes halt facts onto history entries and settle records that it left empty before, and a revert leaves them in place.
