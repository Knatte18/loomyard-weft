# A stop that waits for a human is a knock-off; the orch at full reports

A stop that waits for the operator is now a knock-off at every autonomy level, replacing "severe halt".
The orch's autonomy text also says that at `full` it takes what the table gives it and reports afterwards, never proposing it.

## What changes

- The name changes in code, the orch role files, `docs/overview.md` and the glossary in `internal/heddleengine/glossary.md`.
  The glossary's knock-off line opens: a stop that waits for the operator, posted to Slack when the slack button is on.
- The Slack and relay line opens `[operator] knock-off <slug>:` in place of `[operator] severe halt <slug>:`.
  The producer and every parser change together: `internal/slackengine` (`knockoffmention.go`, `outbound.go`),
  `internal/creelengine/slackpost.go` and the digest in `internal/reportengine`.
  The operator marker and each kind phrase are now exported constants in `internal/creelengine/slackpost.go`.
- The closed classes `internal/stopclass` names are unchanged; they are now the classes that make a knock-off at `full`.
  `ActionSeverePost` becomes `ActionKnockOff`, with the string value `knock-off`.
- `internal/dobbyengine/severe.go` and its test are renamed `knockoff.go` and `knockoff_test.go`,
  and the dobby's wording, config comments and `template.yaml` follow.
- At `full`, an `orch` cell in the role text, and a board call no row names, is taken and reported afterwards.
  The `profile-or-project` row's text in `internal/stopclass` covers taking an entry out of a project as well as giving it one.
  It still counts only when the project's chain sets autonomy or a triage key.

## Persisted names

Three persisted names change, and each reader also takes the old name:

- The dobby's per-run state key `severe` becomes `knock_off`.
  `internal/dobbyengine/state.go` reads an old record's `severe` memory into `KnockOff` and empties the old field,
  so the next write drops the key.
  When both keys are present, the one under `severe` wins, since only an earlier build writes it once this build has run.
- The hub event kind `severe-post` becomes `knock-off`.
  `internal/hubevents/event.go` decodes an old line as `KindKnockOff` and leaves the line as written.
- The Slack line prefix: the slug reader and the relay in `internal/creelengine/slackpost.go` also accept `severe halt`
  through `LegacyKnockOffPhrase`, for a sender on an earlier build or role text.

The reverse does not hold: an earlier binary does not read `knock_off` or the `knock-off` kind.

The door is one-way across more than the dobby:
the dobby's state file, the hub event record and its readers (the `internal/reportengine` digest among them),
the Slack and relay line that the relay and the Slack bridge parse,
and the settlement table's action name and string value (`knock-off`, formerly `severe-post`) all change.
The blast radius names `hubevents` because the event record is the one format every reader shares.

## Check by hand

Not run: a dobby started on a hub whose state file and `hub-events.jsonl` still hold `severe` and `severe-post`,
to confirm the first write moves the state and the digest groups the old events as knock-offs.
Unit tests cover both decodings.

## Merge danger

**Door:** one-way
**Blast radius:** hubevents
