# Price the 5.6 models; fix spans of webster and resumed sessions

The price table had no row for `claude-opus-5-6` or `claude-sonnet-5-6`, although the `opus` and `sonnet` aliases run them,
so their sessions had unknown cost.
Both now have prices, and the `claude-sonnet-5-5` cache read drops from 0.20 to 0.10 dollars per million tokens,
as Anthropic's price page gives it.
A usage record holds the cost computed when it was written, so existing records are not repriced.

The cost report now warns about each model with sessions of unknown cost among the landed runs in its window,
so a new model behind an alias shows up once such a run lands.
Sessions of live or unlanded runs give no warning.
The warnings appear in the Markdown report and under a new `warnings` key in the JSON.
Each names the model, its count of such sessions and the possible causes:
the price table lacks the model, its engine prices no message or a transcript was not read.

Session history, which a launch's expected time is taken from, missed time and whole sessions:

- **Webster's sessions** are now recorded in the run's usage and, when they end done, in the history.
  Its launches take their expected time from that history.
  Standalone mode records nothing.
- **Recovery and fixer sessions** are stopped without anyone waiting on their run.
  Stopping one whose output files all exist now records it as done, rather than stopped, and reports its end.
- **Resumed sessions** keep their first start.
  The new run record carries it as `sessionStartedAt`,
  and a usage record that already holds an earlier start for the session keeps it.
  The span includes the time between the interruption and the resume.
  It also counts toward the cost report's hours for a landed run with no measured active time,
  which are taken from the session spans.

## To check

- A session resumed without its earlier run directory (swept, or on another machine) keeps its first start
  only when the worktree holds a usage record of the session with that start.
  Otherwise its span starts at the resume.
  The sampler (`internal/loomshed/samplersession.go`) and PR review (`internal/landingshed/prsession.go`)
  resume this way when the directory is gone;
  check that the fallback in `UsageRecorder` (`internal/shedadapters/sessionusage.go`) is enough for them.
- The stops in `internal/websterengine/runlevel.go` and `internal/websterengine/beginbatch.go`
  that now record finished sessions have no test of their own.
- A recovery or fixer session is stopped as soon as its output file appears,
  so its closing message can be missing from its counts and its cost read somewhat low.
  This is not changed here.
- On a brokered runner `StopFinishedStrand` only stops the strand.
  Whether the host reports the end of such a session was not checked.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
