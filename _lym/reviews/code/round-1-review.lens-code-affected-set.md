```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I listed what reads, asserts or describes it, and checked whether the diff left any of that wrong.

**What each change affects, and whether the diff covers it**
- **`answerer-start` row** (`stopclass`): the stopclass test, the overview table block, and item_test all cover it.
- **`beam.answerer` and `beam.answerer_timeout_min`**: covered in `beamsetting`, `dobbyengine` (ConfigSpec, the at-least-1 check, the template, config_test), landingshed's unnamed keys, the overview, and the autonomyengine doc.
- **`RoleAnswerer`**: covered in agentconfig's roles list and template, `agentname`, the stencils' `roleOpeningStencils`, and the parity producers.
- **`Spec.ReadOnly` and `SwitchReadOnly`**: covered in the switch maps of both engines, the shellguard doc, the claude and codex manifest tests, and the guard tests.
  - One gap: the PATTERN-engine-parity background was edited to add a Codex exemption that is not in the declared changes (F2).
- **`bracketBody` / `notWordFrom` change**: affects the publish row's patterns. Existing words have no dash, so the publish row behaves the same.
- **`WithLaunchFacts` removed, `Paths.Autonomy` removed**: every caller moves to `WithPresence` (orchcli start, resumecontext, the watchers) and the tests are updated. `hubgeom.Autonomy` keeps other callers (arbiterstop, slackcli, loomcli, orchcli/notify), so it is not dead code.
  - One gap: the module's kind stencils still ask the orch to branch on its own level, which it no longer receives (F1).
- **`AutonomyTableAt`, `RenderActionsAt` and `AutonomyTable` move**: the PATTERN-autonomy-table background, the overview and the test-only allowlist are covered. That allowlist entry is sanctioned by PATTERN-test-only-code, because the function reads its own package's state. No live pointer remains; the only hit is a dated research report.
- **Three role files removed**: OnDemand, the markers_test rows, the orchengine doc, beamcli help, and the pointers in role-chases, role-run-calls, role-slack and role-triage are all covered.
  - One gap: several level-bound rules from role-autonomy.md have no new home (F3).
- **Declared PATTERN changes**: both PATTERN.md entries land with the declared text, and both background files are present.
- **Glossaries**: D13's lines land.

**Findings**

- **F1 — MEDIUM, consistency.**
  - **Where:** `contracts/stencils/autonomy/autonomy-kind-question.md:3` and `autonomy-kind-chase.md:7`.
  - **What:** the question and chase instructions still branch on "your own autonomy `full`". The diff removed the level line from the orch's pointers (`orchengine/prompt.go`, `autonomyLines` deleted). It also removed role-autonomy.md's "Whose value applies" rule, which told the orch how to read its own level. So the orch can no longer tell which branch applies, and PATTERN-autonomy-module says the orch's behaviour must not depend on the level.
  - **Fix:** the module states the level-dependent rule itself, for example by filling a marker from the run's level when it writes the forward file, or by splitting the fragment per verdict. Either way, no instruction asks the orch for its own level.

- **F2 — MEDIUM, consistency.**
  - **Where:** `pattern/PATTERN-engine-parity.md:30-32`.
  - **What:** the diff adds an exemption to the background: `read-only-edit-deny` is keyed to Claude, and a read-only Codex launch carries the shell rows alone. This changes what PATTERN-engine-parity requires, but it is not among the task's declared PATTERN changes.
  - **Why it matters:** Codex has its own write-bounding channel, the workspace-write sandbox with writable roots (`codexengine/command.go:49-104`). The read-only Codex launch does not use it. No `Pattern-Departure:` trailer in the range explains the change.
  - **Fix:** deliver an equivalent bound through Codex's own channel, or refuse a ReadOnly spec on Codex so the question goes to the orch; or else declare the PATTERN change.

- **F3 — MEDIUM, scope.** These rules from the deleted role-autonomy.md were dropped without the Goal asking for it.
  - **Where:** `contracts/stencils/autonomy/autonomy-kind-gate-hold.md` and `autonomy-verdict-operator.md`.
  - **Dropped from "A round the table holds":**
    - "Never change `beam.autonomy` to pass such a round either: the set-autonomy row keeps that the operator's."
    - The ban on accepting a round the arbiter handed on over an input it could not read. The gate-hold stencil mentions the unread input only in the hold note.
    - "lym may have posted the `[operator] held` line of a hold that failed, so post none where you see it."
  - **Dropped from the table legend:** "At `full` an `operator` cell is no ask: hold the run, or leave the entry as it is."
  - **Dropped from "Calls the table gives you":** "Hold a run you would cancel", and "At `full`, take the narrower reading" for a call the arbiter hands on.
  - **Effect:** `docs/overview.md:2340` still states that an `operator` cell at `full` is no ask, but `autonomy-verdict-operator.md` tells the orch to relay every operator item to the operator, at every level.
  - A grep of `contracts/stencils/autonomy/` and `contracts/orchrole/` finds no `beam.autonomy`, set-autonomy, "post none where" or "no ask" text.
  - **Fix:** add the gate-hold rules to `autonomy-kind-gate-hold.md`. Carry the full-level no-ask, cancel-hold and narrower-reading rules in the module's instruction when the item's level is full, or drop the overview line.

- **F4 — LOW, consistency.**
  - **Where:** `contracts/orchrole/role-slack.md:20`.
  - **What:** it says "Where the hub's autonomy is `halts` or `full`". The level is set per worktree, not per hub, and the orch's prompt no longer carries its level.
  - **Fix:** describe lym's posting behaviour without branching on the level. For example: "lym may post only a reply that opens with `[operator]`, so open every reply meant for the operator with it."

**Tool calls**
1. Grep of `hubgeom.Autonomy` callers, ReadOnly mentions in docs, level phrases in stencils, and key mentions in the overview. My context lacked the callers and docs outside the diff.
2. Read of shellguard's Switch const block and the other `SwitchDenyPublish` consumers. My context lacked the switch list.
3. Grep of dobbyengine/doc.go's key description and the overview's "no ask" line. My context lacked them.

I created no throwaway repositories.
