# Take in an account usage that falls before its reset

`usage-drop-within-window` · Task · bug, claude, shuttle · running · Code-Burler-Review

## Seen

On 2026-12-26 lym read both Claude accounts of a machine at 26% of the seven-day window, for a day on end, while they really stood at 22% and 5%.
Every pick went to the account whose window resets first, although the other had far more left.

The provider had reset both accounts' usage early, and left each window's reset time as it was.

## Cause

- `mergeUsage` in `internal/shuttleengine/claudeengine/accountstore.go` replaces a window with the same reset time only by a higher percentage.
  A real drop within a window is therefore never stored, from any source.
- The higher figure was kept for a reason: an idle session's status line goes on reporting the figure of its last answer, stamped with a new read time.
  At the same moment the sessions of one account reported between 9% and 22%.
  So letting the newest status line reading win would make the figure jump, and is no fix.
- lym's own reading from the usage endpoint (`selfreading.go`) is the account's true figure, but goes through the same merge.
  It is also skipped while any status line has refreshed `ReadAt`, so an account with a running session never gets one.

## Wanted

- A reading lym takes from the usage endpoint replaces the stored window, lower or higher, when the reset time is the same.
- Such a reading is taken at the staleness age even while sessions run on the account:
  status line readings no longer put it off. The machine still sends at most one request per account within that age.
- Between two such readings a status line still raises the figure, as today, and never lowers it.
- A session that has had no answer since the last endpoint reading, such as one idle since before an early reset, never raises the figure with its old one.
- With no usable token, or when the endpoint fails, today's behaviour stands.
- A machine whose stored figure is already too high corrects itself at the first endpoint reading, with no step by hand.

## Tests

Extend the existing table of `TestMergeUsage` and the existing tests of the self reading and the status line, rather than adding new files.
Cover the drop at an unchanged reset time, the old figure of an idle session after such a drop, and the endpoint reading taken while a session runs.
Keep the documented rules in the package's `doc.go` and doc comments true.
