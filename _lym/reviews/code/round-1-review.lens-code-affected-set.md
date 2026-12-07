```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each signature, output or behaviour the diff changes, I looked for the callers, tests, docs and rules that depend on it, and checked whether the diff leaves any of them wrong.

**Set per change**

- **`relay` / `relayAnswer` / `handleReply` gain a `now` parameter** (`relay.go:151`, `answerer.go:394`, `mailbox.go:102`). The only callers are in this package: `handleMessage` → `handleReply` → `relay`, and `settleAnswerer` → `relayAnswer`. All are updated in the diff. Covered.
- **`offer` now returns `(bool, error)`** (`release.go:238`). Its one caller, `offerDrafts` at `release.go:211`, is updated. The doc comment on `offerDrafts` gained the dropped-offer sentence. Covered.
- **`runNotice` takes a `RunView` instead of a slug** (`runnotice.go:230`). Its one caller, `runNotices` at `runnotice.go:217`, is updated. Covered.
- **`holdNotice` is rebuilt from the constants `heldAgentOpen` and `heldAgentClose`** (`hold.go:39-40,68-73`). The rendered text is byte-identical: "Agent %s ended a turn without its output files and is held. ".
  - The existing assertion at `hold_test.go:121` still holds.
  - Real `ly:LOOM` notices in the creel journal carry the same sentence, for example the agent `ly:pyt-septim-farm-trial:darn`.
  - The new `HeldNoticeAgent` sits beside the writer and is named in `shuttleengine/doc.go:80`.
  - Covered.
- **New relay-record key `waits` (`agentWait`, `batchedNotice`)** (`relay.go:59`). The record is read and written only through `state.ReadJSON` and `state.UpdateJSON`, with `omitempty`, so PATTERN-tolerant-records holds. Nothing outside the package reads the relay record. Covered.
- **New hub event: a `lym-settle` event with `Delivery: batched`, written through `recordDelivered`** (`module.go:203`, `wait.go:102-104`).
  - It is picked up by the batched report filter at `dobbyengine/reportflush.go:197` and scoped by the run slug.
  - It goes through `hubevents.Draft`, as PATTERN-hub-events requires.
  - Covered.
- **New Tick step "release the waits"** (`mailbox.go:37`). The `Tick` doc comment and the package `doc.go` are updated. Covered.
- **Draft offers re-read against the board.** Described in `autonomyengine/doc.go:61-62` and `docs/overview.md:2349-2350`. Covered.
- **Held-turn notices batched during a wait.**
  - Described in `autonomyengine/doc.go:64-70` and `docs/overview.md:2335-2338`.
  - The "an hour" those texts give matches the constant `heldWaitBound = time.Hour`.
  - The general text at `docs/overview.md:754` ("notifies its parent once per held turn end") describes the shuttle's own post, which is unchanged. Routing is the module's, described at 2335.
  - PATTERN-autonomy-module holds: the bound's mail goes through `dispatch`, so there is no second path to the orch.
  - Covered.
- **A quiet notice the nudge takes no longer goes to a piecer.**
  - New text at `dobbyengine/doc.go:245-246` and `:283`, and at `docs/overview.md:2297-2298`.
  - The existing blanket statements were left unqualified: `docs/overview.md:2274` ("the dobby gives each run notice … to a piecer") and `dobbyengine/doc.go:253` ("each run notice … go to a piecer in place of the orch").
  - The stopclass table rows' wording (`actions.go:331-334`, piecer-start at `overview.md:2419`) is still accurate.
  - Partly covered; see finding 1.
- **Stencils:** none changed, and none describe these behaviours.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Repository rules:**
  - PATTERN-file-length: every touched file is under 1000 lines (`runnotice.go` 643, `hold.go` 442, `wait.go` 159).
  - PATTERN-test-only-code: `HeldNoticeAgent` has a production caller, `wait.go:91`.
  - PATTERN-config-key-names: the only key named is `beam.orch_wake_batched`, in full, in the change description.
  - Covered.
- **Commit messages:**
  - Both commits carry a `Root-Cause:` trailer, and each names the defect its diff touches: `offerDrafts`/`forwardPost` in the first, `runNotice` in the second.
  - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the only test change adds an assertion and removes none.
  - Covered.
- **Research docs that mention run notices or draft offers** (`docs/research/autonomy/stop-classes-2026-11-27.md` and others). These are dated measurement reports, so nothing in the diff forces an edit to them. Not a set member to fix.

**Findings**

1. NIT, consistency, `docs/overview.md:2274` and `internal/dobbyengine/doc.go:253`. Both still say that at `full` every run notice goes to a piecer. The diff now exempts the quiet notice of an idle episode the nudge takes, but only states that exception further down, at `docs/overview.md:2297` and `dobbyengine/doc.go:245,283`. So the blanket sentence is now false as written. The fix is to qualify each blanket sentence ("each run notice but a quiet one the nudge takes", or similar), or to point it at the exception.

Tool calls:
- I searched `docs` and `internal` for passages on the quiet notice, held turn ends and draft offers, because the manifest held no doc readers of the changed behaviours.
- I searched `docs/overview.md` and the doc.go files for statements about piecer run notices and held turn ends, for the same reason.
- I read `overview.md:750-758` and `2270-2278`, `dobbyengine/doc.go:248-258`, and the hold-notice assertions in `shuttleengine` tests, to judge those passages in context and to confirm the notice text stayed the same.

I created no throwaway repositories.
