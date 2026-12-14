```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I traced what it forces outside the edited lines and checked whether the diff leaves any of it wrong.

**Per-change affected set**

1. **`refuseTentedMail` replaces `refuseTentedReceiver` in `checkLocalSend` and `Forward`** (post, reply and forward to an orch of the own hub now pass).
   - Callers: `post` (`internal/creelengine/verbs.go:188`) and `relayReplyCheck` (`internal/creelengine/reply.go:119`) reach `checkLocalSend`, and `Forward` (`internal/creelengine/forward.go:16`) calls `refuseTentedMail`. Covered.
   - `post --interrupt` to an orch now passes `checkLocalSend` and goes on to `interruptBeforePost` → `checkMayAct` (`verbs.go:145-169`, `verbs.go:1118`).
     A non-privileged tented strand is still refused there.
     A privileged tented sender could already interrupt untented strands through `Interrupt`, which has no tented check, so nothing new opens. Covered.
   - `inject`, `InjectWait` and `InjectCommand` (`verbs.go:1060`) still call `refuseTentedReceiver`, so the inject refusal stands. Covered.
   - The cross-hub and cross-machine receive paths (`Deliver` at `internal/creelengine/receive.go:186-189`, `DeliverMachine` at `internal/creelengine/machineinbound.go:83-90`) still use `judgeReceiver`, and their comments (`receive.go:142`, `machineinbound.go:55`, `internal/creelengine/outbound.go:160`) stay accurate. Covered.
   - Tests: `TestStore_TentedSenderMail` gains rows for post, reply and forward to `orch`/`orch2` and for an inject into `orch`.
     `newEnv` lists `orch2`, so the forward row would fail without the change. Covered.
   - Comments: the `internal/creelengine/tenting.go` file header, the `checkLocalSend` doc, the `Forward` doc and the `internal/creelengine/doc.go` paragraph are all updated.
     The `Inject` doc at `verbs.go:1003` stays accurate. Covered.
   - `internal/shuttleengine/tenter.go:403` (the error when a revived strand cannot be marked untented) is about strand revival and still holds for non-orch receivers. No change needed.
   - Stencils, CLI help and heddle policy: no statement of the tented-mail rule found (`internal/heddleengine/board-policy.md`, `*.yaml`, `*.md` under `internal/`). Nothing to cover.
   - Rule documents:
     - `PATTERN.md` `PATTERN-agent-addressing` and `PATTERN-tent-exits` entries, `pattern/PATTERN-tent-exits.md` Rule line, `docs/overview.md:836`: updated, covered.
     - `pattern/PATTERN-agent-addressing.md` In-one-hub bullet: updated, covered.
     - `pattern/PATTERN-agent-addressing.md` `Rule:` line of "Tented to untented": not updated. See F1.
     - `pattern/PATTERN-agent-addressing.md` Held by list: unchanged and still right, since the same tests hold the rule.
2. **Shortened `PATTERN.md` entries (commit 55ed85484)**
   - `PATTERN-agent-addressing`: "with the sender confirmed" → "sender-confirmed" and "via the Slack relay" → "via Slack relay". Meaning kept.
   - `PATTERN-tent-exits`: "routes holding credentials" → "tokens" and "but one an older lym writes mid-session" → "bar an older lym's mid-session write". Meaning kept.
     "creel's daily budget" → "creel's budget" drops the time bound the background's Rule states. See F2.
3. **Commit messages and departures**
   - a6f2fa090 carries a `Root-Cause:` trailer naming the defect the diff removes (the in-hub check refused the own hub's orch). It holds.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer, and none needed.
   - The rubric's "Declared PATTERN changes landed" check doesn't apply, because the directive declares no PATTERN changes.

**Findings**

- **F1** — severity MEDIUM, class `consistency`, location `pattern/PATTERN-agent-addressing.md`, the `Rule:` line of `## Tented to untented` (line 24 area).
  The Rule line still says creel carries no tented-to-untented mail at all ("creel carries none, as a post, a reply, an inject or a forward, in one hub, across hubs or across machines").
  The bullet the diff edits (lines 29-31) and the `PATTERN.md` entry ("never tented to untented but mail to own hub's orch") now admit a post, reply or forward to an orch of the own hub.
  The Rule text contradicts its own bullet and its index entry.
  Fix: carry the exception in the Rule line, for example "… creel carries none … bar a post, reply or forward to an orch of the sender's own hub".
  Evidence: `pattern/PATTERN-agent-addressing.md`, the `## Tented to untented` Rule paragraph and bullets as read.
- **F2** — severity LOW, class `consistency`, location `PATTERN.md:67` (`PATTERN-tent-exits` entry).
  Shortening "Slack within creel's daily budget" to "Slack within creel's budget" drops the daily bound.
  The background's Rule (`pattern/PATTERN-tent-exits.md`, `## Slack and mail`) and `creel.tented_slack_daily_bytes` make it a per-day, per-hub budget, so the index entry no longer states the rule's limit.
  Fix: keep "daily" and cut a word elsewhere if the cap needs it.
  Evidence: the `PATTERN.md` diff hunk at line 67, and the base text in `git show d9c0253a:PATTERN.md` line 67.

**Seen but not mine:** the refusal of an inject into an untented own-hub orch names `RelaunchWayForward` ("turn … on … and relaunch ly:orch under tenter", `internal/creelcli/tenting.go:176-179`). That way forward can't be followed for a prime orch. The diff leaves this text unchanged; it belongs to the handler and focus item 3.

**Tool calls**
- `verbs.go` `interruptBeforePost` and `checkMayAct`: to settle whether `post --interrupt` to an orch opens a new path; the manifest lacked both bodies.
- `internal/creelcli/smoke_broker_test.go` and a grep of `internal` md/yaml: to find tests and stencils that state the tented-mail rule, which the manifest lacked.
- `internal/heddleengine/board-policy.md` and a stencil grep: to rule out a stencil or policy statement of the rule.

I created no throwaway repositories.
