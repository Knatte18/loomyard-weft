```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on one concrete input, including failure cases.

**Per function or branch: the case I ran and the result**

- `readAnswererVerdict`, `decide` branch:
  - A verdict with `rests_on` empty or only whitespace returns written plus the error "a decide verdict names no rests_on". Correct.
  - A full verdict returns nil. Correct.
  - `verdict: foo` falls to the default branch, which names all three values. Correct.
- `settleAnswerer`, `decide` case: a written, readable `decide` verdict stops the strand, then calls `recordDecision`. Correct.
- `recordDecision`, first settle with `Recorded` false:
  - The verb returns OK, so `Recorded` is set, `putAnswerer` runs, the batched event is recorded, then `relayAnswer` runs. Correct.
  - The verb refuses, so `startHandOn` runs with the cause and the decision. Correct.
- `recordDecision`, retry with `Recorded` true after a reply error that was not a refusal: the next tick re-reads the entry and the verdict file, then only answers. Correct.
- `recordDecision`, `putAnswerer` fails after the verb succeeded: the next tick runs `decision add` again, which writes a duplicate entry. The summary's design decisions name this; finding 3.
- `recordDecision`, the reply after a successful record is refused by creel: the hand-on reason quotes the answer text, which names the recorded entry, so the orch is told. Correct.
- `addDecision`, `Verb` nil: returns an error, which leads to a hand-on. Correct.
- `addDecision`, the child ends with no envelope (killed, crashed, or `ctx` cancelled at dobby shutdown):
  - The error is reported as "lym did not record the answerer's decision", and the question goes to the orch at once with no retry.
  - The relay cannot know that nothing was recorded, and a cancelled tick turns a decision it could have recorded into an escalation. Finding 1.
- `addDecision`, envelope `{ok:false}` with an empty `error`: `errors.New("")` gives a hand-on reason with an empty cause "()". This is an edge case; I fold it into finding 1.
- `addDecision`, multi-line title or decision text: `insertDecision` refuses it, which leads to a hand-on. Correct.
- `addDecision`, a value starting with `-`: pflag takes the next argv as a string flag's value. Correct.
- `decisionAnswer`: renders the title quoted and names the label. Correct.
- `decisionCallerRefusal`, switch: the arbiter label is unchanged, and the answerer label routes to `answererCallerRefusal`. A sampler strand passing `--by answerer` is refused. Correct.
- `answererCallerRefusal`:
  - An empty strand is refused. Correct.
  - `hub:RELAY` with chain `[hub:orch]` passes. Correct.
  - `hub:beam-b:RELAY` with chain `[hub:beam-b:orch, hub:orch]` passes. Correct.
  - `hub:beam-c:RELAY` off the chain is refused. Correct.
  - When the chain read fails, it returns `decisionParentUnresolved`. That text says "the operator's own unnamed shell may still run the verb", but that shell is refused the answerer label. Finding 2.
- `relayOfOrch`:
  - `hub:orch` gives `hub:RELAY`, since an empty slug selects `FormatProgram`.
  - `hub:beam-b:orch` gives `hub:beam-b:RELAY`.
  - A name that does not parse gives "", and a non-empty caller never matches it.
  - These match `relayengine.Sender`, whose slug is `geom.Slug`, and the hubgeom orch name, whose segment is the worktree name. `DobbyGeometry` sets the slug to the worktree name. Correct.
- `decisionVerb` `--by` check: `answerer` is admitted. `decisionReplaceVerb` (`decision.go:1327`) and the ruling verb (`ruling.go:109`) still refuse it. Correct.
- The `usernote.go` rename from `boardEnvelope` to `verbEnvelope`: no change in behaviour. Correct.

**Findings**

1. **LOW**, design. `internal/relayengine/decision.go:31-33`, in `recordDecision` and `addDecision`.
   - Every `Verb` error is reported as "lym did not record the answerer's decision" and handed on at once. That includes a child that ended with no envelope, which could have committed before it died, and a cancelled tick context at dobby shutdown.
   - So the hand-on can claim no record exists when one does, and the orch may record the decision a second time. A cancelled tick turns a decision the next tick could have recorded into an escalation.
   - Only an envelope with `ok:false` is a clean refusal.
   - Evidence: `internal/beamcli/lymchild.go:44-67`, where a timeout or kill returns "printed no envelope". Also `decision.go:52-61` in the diff, where every error leads to a hand-on.

2. **LOW**, consistency. `internal/loomcli/decisionlabels.go:37-39`, in `answererCallerRefusal`.
   - When the chain read fails, the refusal reuses `decisionParentUnresolved`. Its way forward says "the operator's own unnamed shell may still run the verb", but the same function refuses an empty strand the answerer label (lines 34-36).
   - That way forward names a step that fails.
   - Evidence: `internal/loomcli/decision.go:691-693`.

3. **LOW**, design. `internal/relayengine/decision.go:35-38`.
   - When `putAnswerer` fails after `decision add` succeeded, `Recorded` stays false in the stored entry. The next tick runs the verb again and records a duplicate entry.
   - The landing summary accepts this. I report it because it is a failure path that leaves state inconsistent.
   - Evidence: `answerer.go:509-516` (`putAnswerer`), and `settleAnswerers` re-reads `record.Answerers[id]` on each tick (`answerer.go:289-317`).

I created no throwaway repositories.

Tool calls:
1. Read `lymChildTimeout` and `lymChildPipeWait` in `internal/beamcli/lymchild.go`, and grepped `Relay.Tick` for locks. My context lacked the child's timeout value, which I needed to judge the no-envelope path.
