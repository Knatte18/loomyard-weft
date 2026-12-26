# Take in an account usage that falls before its reset

When Claude's provider resets an account's usage early, the window keeps its reset time and its percentage falls.
The stored usage record took only a higher percentage at an unchanged reset time, so it kept the old figure until the window's reset.
The account pick then weighed accounts by figures that were too high.

What changes:

- A reading from the account usage endpoint replaces the stored window at the same reset time, lower or higher.
- That reading is due ten minutes after the last try, also while sessions run on the account.
  Before, any status line reading put it off, so an account with a running session never got one.
  The machine still sends at most one request per account in ten minutes.
- Between two endpoint readings a status line raises the figure and never lowers it, as before.
- A session with no answer since the last endpoint reading no longer changes the record.
  An idle session's status line goes on reporting the figure of its last answer, which may be from before an early reset.

A record whose figure is already too high corrects itself at the first endpoint reading.
On an account that has never had an endpoint reading, for example because its login gives no usable token, status lines work as before.

## Design decisions

- The usage record gets a new field, `endpoint_read_at`, the time of the last reading the endpoint gave.
  It is separate from `self_read_at`, which also marks failed tries, so a failed request never holds back a status line.
- A session's last answer is read from its transcript and its subagents' transcripts.
  The launch's activity stamp also moves on a prompt or a tool call, so it does not show that an answer came.
  Entries that used no input tokens, such as those Claude Code writes for an API error, are no answer.
- A session whose transcript is missing or does not read counts as having no answer since the endpoint reading.
- An endpoint answer that holds a window as null still leaves the stored window in place until its reset.
- The endpoint is still asked only when accounts are weighed for an admission, a pick or the account views.

The test row that expected no request after a fresh status line reading now expects the request and the lower figure.
No new test function or test file is added.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
