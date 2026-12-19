```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions** (decision record only: the board entry's `## Goal`, with no `Added after Discussion` entries and no `## Rulings`)
- G1, the Scope paragraph: "When a fresh usage reading carries no five-hour window, drop the stored one and treat the window as absent, as for A, so the pick and the fallback cap never weigh a stale five-hour figure."
- The `## What happened` and `## Where to look` paragraphs give context. They hold no further goal point.

**Per change**
- C1: the `mergeUsage` drop condition and its doc comment, `internal/shuttleengine/claudeengine/accountstore.go:111-132`. Traces to G1, built only in part (see F1).
- C2: the `TestMergeUsage` rows `AWindowOnlyOneSideHoldsIsKeptWhileItsResetIsAhead` and `AStoredWindowTheReadingLacksIsDroppedOnceItsResetPassed`, `accountstore_test.go:42-53`. Forced by C1.
- C3: prose on absent and lacking windows in `doc.go:190-193`, `forecast.go:144-145` and `:199`, `accountkeeper.go:288` and `beammodes.go:122`. Forced by C1: the old wording "reported other windows but never this one" goes false once a window can be dropped from a record.
- C4: `writeExecutable` now writes under `syscall.ForkLock`, and `TestShellGuardDenies_PythonRowAsksTheHubOnAMatch` now uses it. This is commit 8ac34bc, at `envfile_integration_test.go:25-39` and `hookcmd_integration_test.go:573`. It traces to no decision, no traced change forces it, and no trailer explains it (see F2).

**Per decision**
- G1 is built by C1, which C2 and C3 support, but only in part (F1).

**Findings**

F1
- severity: MEDIUM
- class: decision
- location: `internal/shuttleengine/claudeengine/accountstore.go:128-132`
- summary: G1 asks for the stored five-hour window to be dropped and treated as absent when a fresh reading lacks it. `mergeUsage` drops it only once the window's reset is at or before the reading's latest `ReadAt`. Until then a reading that lacks the window keeps the stored figure, and the pick and the fallback cap still weigh it. The window does not read as absent "as for A".
- What holds: `readWindow` (`accountverbs.go:484-489`) refuses a reset further ahead than the window's length. So a kept five-hour window was read within the last five hours, and the board entry's "stale" figure is excluded.
- What is missing: the narrowing is the writer's choice. It is argued only in `_lym/landing/summary.md` under "Design decisions". No `Added after Discussion` entry or ruling records it, and the change description does not name it as an unrecorded parent correction.
- fix: leave the code in place and defer to the run's parent. The parent rules whether the reset-passed condition meets G1, or whether the entry's literal immediate drop is required.
- evidence: `_lym/discussion/decision-record.md` (the Goal's `## Scope`); `accountstore.go:121-132`; `_lym/landing/summary.md` ("A window is dropped only after its reset has passed.").

F2
- severity: LOW
- class: scope
- location: `internal/shuttleengine/claudeengine/envfile_integration_test.go:25-39`
- summary: Commit 8ac34bc fixes a "text file busy" race in a hook test's stub writer. No Goal point asks for it, no traced change forces it, and no trailer or line of the change description explains why it is in this task.
- fix: state in the change description what forced it, such as the gate failure it unblocked, or move it to a board note for a separate task.
- evidence: commit 8ac34bc's message, "fix: write the python hook test's stub lym without a concurrent fork holding it open"; `_lym/landing/summary.md` never mentions it.
- Outside my lens: other stub writers in `hookcmd_integration_test.go` still call `os.WriteFile` with mode `0o755` from parallel tests, at `:194` and in `newTurnHookFixture` at `:265` and `:269`. That belongs to the correctness and affected-set lenses.

Tool calls: none. Everything I needed was already in the inherited context.
Throwaway repositories created: none.
