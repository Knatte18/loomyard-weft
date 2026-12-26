# Take in a Claude account's usage drop before the window resets

The provider can reset an account's usage early and leave each window's reset time as it was.
The stored figure then stayed too high, because at an unchanged reset time only a higher percentage replaced it,
and the account pick chose by figures that were wrong.

A reading from the usage endpoint now replaces the stored window at an unchanged reset time, lower or higher.
It is also taken while sessions run on the account:
when an account is weighed for an admission, a pick or the account views, and no reading was tried in the last ten minutes.
Status line readings no longer put it off, and a machine still tries at most one request per account in that time.
A stored figure that is already too high corrects itself at the first successful endpoint reading of that window.

## Design decisions

- A status line still only raises a figure at an unchanged reset time, because it repeats the figure of its session's last answer.
  Letting the newest reading win would make the figure jump between sessions.
- Once an account has an endpoint reading, a status line changes no window unless its session had an answer since then.
  This keeps an idle session from restoring the figure it held before an early reset.
  The answer is read from the session's transcript and its subagents' transcripts,
  and an entry with no input tokens, such as an API error, does not count.
- A status line whose transcript is unknown or unreadable therefore records no window after the first endpoint reading.
- The usage record gains `endpoint_read_at`, the time of the last successful endpoint reading.
  A failed request leaves it as it was, so the rule for unanswered sessions stays in force after a later failure.
  An account that never got an endpoint reading, for example with no usable token, behaves as before.

## To check by hand

- The tests do not cover a live early reset.
  On a machine whose stored figure is too high, check that the account views show the endpoint's figure.
- A window the endpoint reports as null, one not yet started, keeps its stored figure while its stored reset is ahead.
  Check that this is acceptable if an early reset makes the endpoint report a window that way.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
