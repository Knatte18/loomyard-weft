```yaml
lens: repo-invariants
outcome: reported
```

Lens repo-invariants: for each card, I checked test seams and tier tags, doc text the card falsifies, and card order.

**Per-card list**
- Card 1: no shared struct field is added (held). The new `verbfamilies_test.go` is tier0 only, so it passes `TestTierTags_OneTierPerTestFile` (held). The `doc.go` files name no test it moves (held). Order: it runs before cards 2–4 (held).
- Card 2: `shellEpisode` is a new type, not a field of a shared struct (held). The `TestPlanShellWindowFix` file is unnamed, but every candidate file is tier0 (held). No `doc.go` text describes the episode decision (held).
- Card 3: no struct change (held). The table is tier0 (held). No doc text (held).
- Card 4: no struct change (held). Tier0 (held). `generation.go:42` cites a contract test that stays (held).
- Card 5: tier0. Its test leaves `bar_test.go` and the file keeps tier0 tests (held).
- Card 6: the rig files hold no test function, so the tier guard has nothing to check (held). Order: it moves every shared helper before cards 7–10. **Broken for helpers declared in the Linux-only `bindings_integration_test.go`** (finding F1).
- Card 7: `strandflow_integration_test.go` is tier2 only (held). Order after cards 2–6 (held).
- Card 8: `windowflow_integration_test.go` is tier2 only (held). Order: it depends on F1 (`setFollow`).
- Card 9: tier2 only (held). Order: it deletes the file that still defines helpers card 8's untagged file calls (F1).
- Card 10: tier2 only, with `TestShowToggleOutcome` moved from tier1 into the tier2 file, so one tier per file (held). It deletes `attachgeometry_integration_test.go`, which card 6 emptied (held).
- Card 11: deletes only (held). `doc.go:244,258,282` and `generation.go:42` name only kept contract tests (held).
- Card 12: no field is added to `reedCLI` (held). Tier0 table (held). `reedcli/doc.go` names no test (held).
- Card 13: no struct change (held). Tier0 (held).
- Card 14: `smoke_test.go` stays a support file (held). The stale `tmux || llm` header is fixed in the card (held). `deferHubRelease` callers run `t.Chdir` cleanup first, LIFO (held).
- Card 15: `windowflow_integration_test.go` in reedcli is tier1 only and names no tmuxkit export, so tier-purity holds (`cmd/lym/tierpurity_test.go` scans per file; support files are skipped).
- Card 16: tier2 only (held). `smoke_resume_test.go` keeps only tier3 (held).
- Card 17: tier2 only (held). It runs after card 16, which edits `TestSmokeSessionReconcile` (held). `cwdmutation_test.go:32,50` stay true (held).
- Card 18: tier2 only (held).
- Card 19: deletes only. `tiersleep_test.go:20` still names `barpush_test.go`, which stays (held).
- PATTERN files and `pattern/` backgrounds: no `pattern/*.md` or `PATTERN.md` line names a reedengine or reedcli test or test file, so no card falsifies them (held).

**Findings**

F1 — MEDIUM, class consistency. Location: `_lym/plan/06-reedengine-tier2-rig.md` (Intent, the helper inventory), with cards 8 and 9.
- Summary: card 6's list of shared tier2 helpers leaves out top-level declarations of the Linux-only `bindings_integration_test.go` that other cards' files use.
  - `setFollow` is used by `follow_integration_test.go` (card 8).
  - `currentWindow` is used by `follow_integration_test.go`, `ownwindow_integration_test.go`, `window_integration_test.go` and `windoworder_integration_test.go`, all card 8 files.
  - In `bar_integration_test.go` (card 9), `expand` is used by `tmuxconf_integration_test.go` (card 10).
- Effect: after card 8, the untagged `windowflow_integration_test.go` calls a helper defined only under `//go:build linux`.
  - The overview's claim that the family files compile on every platform fails off Linux.
  - The Linux gate passes, and `cmd/lym/crosscompile_test.go` builds only `GOOS=linux`, so no gate catches it.
  - Card 9 then deletes that file, and its rule moves "a helper only a deleted file used" into its own file only.
- Evidence: my sixth tool call listed top-level declarations of each tier2 file that other test files use. It reported `bindings_integration_test.go:setFollow -&gt; follow_integration_test.go`, `bindings_integration_test.go:currentWindow -&gt; follow_integration_test.go ownwindow_integration_test.go … windoworder_integration_test.go` and `bar_integration_test.go:expand -&gt; … tmuxconf_integration_test.go`.
- Caveat: that scan matches whole words, so a use may be a same-named local or method call. Each name needs a read at its call site before the fix.
- Fix: card 6 runs a repository search for every top-level declaration of a tier2 file used from another file, and names the search in its Intent. Every hit goes into the rig, or into the Linux pty file when its body is Linux-only.

No other invariant is broken under this lens. I created no throwaway repository.

Tool calls:
1. `cmd/lym/tiertags_test.go` header, plus a grep of `cmd/lym` for GOOS guards: I needed the tier-tag rule and any per-OS guard.
2. A grep of `PATTERN.md` and `pattern/*.md` for reed test references: needed for the doc-falsification check, which the manifest lacked.
3. A grep of `reedengine/doc.go` and `reedcli/doc.go` for test and changed-symbol references: I had only partial doc.go lines.
4. The headers of `cmd/lym/crosscompile_test.go` and `cmd/lym/tmuxisolation_test.go`: to learn which platforms are compiled by a gate.
5. A grep of the per-OS tier2 files for syscall, unix or `/proc` tokens: to check that folding into untagged files compiles.
6. A scan of each tier2 file's top-level declarations used from other test files: to check card 6's helper inventory against card order.
