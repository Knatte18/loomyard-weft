# Relay answerer settles a decision the run's records already imply

The run relay's answerer could only answer a question or escalate it.
A question that asked the parent to record a decision therefore always went to the orch,
even when the run's own records already settled it.
Two examples: a recorded call that lacked `--all` while the record's Question asked for the whole tree,
and a `No test seam` for a fix in policy data that the answerer had already checked in the diff.
The run then held until the orch read the question, recorded the decision and replied.

## What changes

- **A third verdict, `decide`.**
  The answerer's verdict file takes `verdict: decide` with `title`, `decision`, `rationale` and `rests_on`,
  the lines of the entry or the record the decision follows from.
  The verdict reader refuses a `decide` that lacks any of the four.
- **The relay records it.**
  On `decide`, the relay runs `lym loom decision add <slug> --by answerer --title … --decision … --rationale …` under its own program name,
  so the answerer's launch stays read-only.
  The rationale ends with `It rests on: <rests_on>`, so the record names its grounds.
  The relay then replies to the asker with the recorded entry, as it relays an answer,
  and records a hub event delivered to the batched report, so the orch sees one line per decision and is never woken.
- **A decision the verb refuses goes to the orch.**
  A failed or refused `decision add` hands the question on with the decision and the cause.
  The verb's own checks still apply, including the closed-scope refusal from the first Code-Review round,
  which a bug entry's `No test seam` entry passes.
- **`decision add` takes `--by answerer` from the run relay alone.**
  The caller must be the RELAY program beside an orch on the run's beam chain:
  `<shortname>:RELAY` for the prime's orch, `<shortname>:<beam>:RELAY` for a beam's.
  Any other caller, the operator's unnamed shell included, is refused with a way forward naming `--by parent` and `--by operator`.
  `decision replace` and `decision rule` do not take the label.
- **The answerer's prompt** gains a section on when it may settle a decision:
  only when the decision follows from the entry or the record,
  by resolving a contradiction inside them toward their stated Question or Goal,
  or by recording a `No test seam` whose reason it confirmed in the run's diff.
  Design choices the records leave open, scope widening, views across runs, operator-only steps and doubt still escalate, as before.
  The reply instruction tells the asker that an answer naming a recorded decision points at that record entry.

The relay package doc, the loom CLI doc and help text, the overview, the run-relay pattern background,
and the discussion spec's sentence on who may lift the red-first gate are updated to match.

## Design decisions

- The label is checked against the run's beam chain, not against any RELAY name,
  so a relay of an unrelated beam cannot record on a run.
  The program name is built from each chain orch's name through `agentname`, with no second copy of the naming rule.
  The `answerer` label is `agentname.RoleAnswerer` in both packages.
- The relay record's answerer entry keeps `recorded: true` once the verb succeeds, before the reply goes out.
  A reply that fails and is retried on a later tick only answers, so the decision is not recorded twice.
  If writing that flag itself fails after the verb succeeded, the next tick runs the verb again:
  that is the only path to a duplicate entry, and a duplicate is easier to notice and drop than a missing one.
- The relay's lym-verb envelope type, until now used only for board calls, is renamed from `boardEnvelope` to `verbEnvelope`.
- The arbiter's caller check moved beside the answerer's into `internal/loomcli/decisionlabels.go`.
  That keeps `decision.go` at its line-count ratchet.

## To check by hand

No live dobby has run a `decide` verdict.
Running `lym loom decision add` as the relay's child from the prime and from a beam worktree is covered only by the caller-rule rows and the relay test's verb stand-in.

## Merge danger

**Door:** two-way
**Blast radius:** relay
