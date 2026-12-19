# Relay answerer settles a decision the run's records already imply

The run relay's answerer could only answer a question or escalate it.
A question that asked the parent to record a decision therefore always went to the orch,
even when the run's own records already settled it, and the run held until the orch recorded it and replied.
Two examples: a recorded call that lacked `--all` while the record's Question asked for the whole tree,
and a `No test seam` for a fix in policy data that the answerer had already checked in the diff.

## What changes

- **A third verdict, `decide`.**
  The answerer's verdict file takes `verdict: decide` with `title`, `decision`, `rationale` and `rests_on`,
  the lines of the entry or the record the decision follows from.
  The verdict reader refuses a `decide` that lacks any of them.
- **The relay records it.**
  On `decide`, the relay runs `lym loom decision add <slug> --by answerer` under its own program name,
  so the answerer's launch stays read-only.
  The rationale ends with `It rests on: <rests_on>`, so the record names its grounds.
  The relay then replies to the asker with the recorded entry, as it relays an answer,
  and lists the decision in the orch's batched report without waking the orch.
- **A decision the verb does not record goes to the orch**, with the decision and the cause.
  A call that ended without an answer is handed on as one that may already have recorded the decision.
  The verb's own checks still apply, including the refusal once a run's scope is closed,
  which a bug entry's `No test seam` entry passes.
- **`decision add` takes `--by answerer` from the run relay alone.**
  The caller must be the RELAY program beside an orch on the run's beam chain:
  `<shortname>:RELAY` for the prime's orch, `<shortname>:<beam>:RELAY` for a beam's.
  Any other caller, the operator's unnamed shell included, is refused with a way forward.
  `decision replace` and `decision rule` do not take the label.
- **The answerer's prompt** says when it may settle a decision:
  only when the decision follows from the entry or the record,
  by resolving a contradiction inside them toward their stated Question or Goal,
  or by recording a `No test seam` whose reason it confirmed in the run's diff.
  Design choices the records leave open, scope widening, views across runs, operator-only steps and doubt still escalate.
  The reply instruction tells the asker that an answer naming a recorded decision points at that record entry.

The package docs, the verb's help text, the specs, the overview and the run-relay pattern background are updated to match.

## Design decisions

- The label is checked against the run's beam chain, not against any RELAY name,
  so a relay of an unrelated beam cannot record on a run.
- The relay keeps `recorded: true` on its answerer entry once the verb succeeds, before the reply goes out,
  so a reply retried on a later tick does not record the decision twice.
  If writing that flag itself fails after the verb succeeded, the next tick runs the verb again.
  The flag is written after the call because marking before it could lose a decision,
  and a duplicate entry is easier to notice and drop than a missing one.
- The arbiter's caller check moved beside the answerer's into `internal/loomcli/decisionlabels.go`.

## To check by hand

- No live dobby has run a `decide` verdict.
  A relay test runs the built `lym loom decision add` as the prime's relay;
  a beam's relay is covered only by the caller-rule test rows.
- The way forward of the `answerer`-label refusal when the beam chain does not read,
  in `answererCallerRefusal` (`internal/loomcli/decisionlabels.go`).
  It names a retry or `--by parent`; a test row pins the text.

## Merge danger

**Door:** two-way
**Blast radius:** loom
