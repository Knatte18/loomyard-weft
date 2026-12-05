---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmwire/doc.go:114
    summary: The package doc still says a running server drains for a server of another handshake version or slot count, but it now drains only for more slots.
    fix: "In internal/farmwire/doc.go line 114, change \"It drains for a server of another handshake version or slot count.\" to \"It drains for a server of another handshake version or of more slots.\""
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/serve.go:316
    summary: The doc of the server's draining field still names a server of another slot count as a drain cause, the rule the diff changed in answerHandoff.
    fix: "In internal/farmserve/serve.go line 316, change \"// draining is set once the server drains for a server of another handshake version or slot count.\" to \"// draining is set once the server drains for a server of another handshake version or of more slots.\""
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1097
    summary: docs/overview.md and the FarmSlotsKey doc still say gate.farm.slots sets the run slots the farm's server offers, while a running server now keeps a larger count another hub names.
    fix: "In docs/overview.md line 1097, say `gate.farm.slots` is the run slot count a start passes the farm's server, and that a running server keeps the larger of its own count and the one a start names; keep the 0 clause. In internal/gateslot/keynames.go line 38, change the doc of FarmSlotsKey to \"FarmSlotsKey is the gate.yaml key of the run slots a start of the farm's server names, 0 keeping the farm's own count; a running server keeps the larger count.\""
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:51
    summary: The Blast radius names farm, but the runBuild change in internal/gatecli/build.go runs on every gate test call with a shared build, local runs included, so a defect there breaks the gate beyond the farm.
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** farm` to `**Blast radius:** gate`."
---

The diff does both things the board entry asks for.
`runBuild` now marks the build done only once its shell has started, and a new tier-0 test drives `rerunOnLocalSlots` and then `runListed`.
That test fails on the base code, where the second tier ran `exit 0` without a build.
`answerHandoff` and `offersSlots` now let the larger slot count hold, and `pair` prints and returns a line saying which count holds.
Every focus entry was driven, and the lenses found no correctness, test or scope defect.
Four LOW consistency gaps remain: doc lines the diff left stale, and the change description's blast radius.

### [LOW] farmwire package doc keeps the old drain rule

**Location:** internal/farmwire/doc.go:114

**Issue:** It says the running server "drains for a server of another handshake version or slot count".
Since `internal/farmserve/handoff.go:183` the server drains only for a handoff naming more slots than it offers, and a smaller count joins.

### [LOW] The server's draining field doc keeps the old drain rule

**Location:** internal/farmserve/serve.go:316

**Issue:** The field doc names "a server of another handshake version or slot count" as the drain cause.
The diff corrected the same sentence in `farmserve/doc.go` and the `handoff.go` header, but not here.

### [LOW] The overview and the key's doc describe gate.farm.slots as the count the farm offers

**Location:** docs/overview.md:1097

**Issue:** `docs/overview.md:1097` says `gate.farm.slots` "sets the run slots the farm's server offers".
`internal/gateslot/keynames.go:38` says the same of `FarmSlotsKey`.
Under the new rule a farm can offer more than a hub's setting when another paired hub names more.
`docs/gate-farm.md` documents the new rule, but these two do not.

### [LOW] The blast radius leaves out the gate's build path

**Location:** _lym/landing/summary.md:51

**Issue:** The summary calls the blast radius `farm`.
The first commit changes `runBuild`, which `runGreenAware` (`internal/gatecli/run.go:652`) calls on every slotted tier that opts into the shared build, whether or not it touches the farm.
So a defect there breaks local `lym gate test` calls too.
The `two-way` Door holds: no record or wire format changes, the handshake version is unchanged, no data is deleted and nothing is pushed.
Reverting the diff brings back the exact-match drain.

## Rejected

- Reinterpretation under PATTERN-config-layers for `gate.farm.slots`: no stored value changes meaning, and no rewrite could keep the old behaviour, so a reinterpretation does not apply. The stale descriptions are filed as F3.
- No test of a handoff that names no count: under `handoff.Slots > s.opts.Slots` zero is no separate branch, and a single case gets no finding under the test-economy rule.
- `farmSlotsLine` states the rule, not the live count: the Idea asks which value holds, and "the larger of its own count and N" answers that. The farm's live count is not known when `pair` prints, since the start runs asynchronously.
- The new budget test as a row of the `runBuild` table test: that table never reaches `rerunOnLocalSlots`, and the Idea asks for a test of the rerun path, so the separate test is justified.
- A lower count needing a root `kill` on the farm machine: this follows from the "larger one" option the Idea names. `docs/gate-farm.md`, the `start` help and the `pair` line all state it, and `kill <pid>` as root is already the documented way forward in `farmserve`'s lock refusal.
