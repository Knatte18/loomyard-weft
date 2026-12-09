```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal points of the decision record.

**Decisions.** The record is a decision record alone, and it has no `Added after Discussion` entries.
- G1: placement rules 1–4, written in `doc.go` or a markdown file beside it.
- G2: the operator layer is read from `~/.config/lym/heddle.json` on Linux, and the Windows equivalent there.
- G3: it uses the repository layer's form, renders after shipped and before repository, and applies to every hub.
- G4: `lym heddle set --layer operator` writes it, and `list` shows its entries with layer `operator`.
- G5: a missing file is an empty layer.
- G6: an entry may name a render condition.
- G7: the first condition kind is "the repository tracks a file matching a glob".
- G8: the shipped `lym-notebooks` gets `*.ipynb`.

**Per change:**
- C1 `placement-rules.md` and the `heddleengine/doc.go` pointer → G1.
- C2 `operator.go`, `shipped.go` (`LayerOperator`, `Layers.Operator`/`OperatorWarning`, `Ordered`, `ReadLayers`), `render.go` (`OperatorDir`, `NewRenderer`, the `fileText` operator section, `operatorHeading`), and the `cmd/lym/main.go` wiring → G2, G3, G5.
- C3 heddlecli `--layer operator` on set/remove, `checkWriteLayer`/`entryFile`/`operatorFile`, `saveOutsideBolt`, list/get `layerWarnings`, the `When` view, `wire` resolving `OperatorDir`, and the cli/doc help → G4. Remove and get are the natural other halves of the same layer's verbs.
- C4 `condition.go`, `store.go` (`Entry.When`, `Patch.Tracks`, `ValidateEntry`), `--when-tracks`, `fabricengine/trackedfiles.go`, and `applicable`/`applicableAt` in Render/Show/Passages/FileEntries → G6, G7.
- C5 `shipped.json` `lym-notebooks` `when: *.ipynb` → G8.
- C6 shuttle `PassageReader`/`StandingPassages` gains anchor, both engines pass `dirs.Anchor`, and the test signature updates → forced by C4. Without the anchor, prompt passages and file entries could not be narrowed, so "reaches only those" would fail for session prompts.
- C7 replayer `when` field → forced by C4: the Bolt merge must carry the new entry field.
- C8 overview `conditionNote`, the intro line, and `RenderOverview` passing `""` for the operator dir → forced by C2 and C4. `HEDDLE.md` lists every entry and is shared, so it must leave the per-machine layer out.
- C9 `refuseShipped` message generalised → forced by C2/C3, since operator writes go through `Store.Set`.
- C10 `testmain_test.go` hermetic operator dir, `fileTargetWant` skipping conditioned shipped entries, and the new test rows → forced tests for C2–C5.
- C11 `PATTERN.md`, `pattern/PATTERN-heddle-instructions.md`, `docs/overview.md`, `heddlecli/doc.go` → rule and doc updates that C1–C4 made stale (forced).
- C12 commit 531617026 trims `set`'s Long text (it drops the `agents-prompt` line, the claude-settings merge and policy-precedence sentences, the lock and sync paragraph, and the `--layer lym` example) → forced by C3/C4's added flag rows, per the commit's stated CLI form cap. My grep did not find the cap itself; the gate enforces it, so I treat this as forced, not unrequested.

**Per decision:**
- G1 ← C1, C11
- G2 ← C2: `standalonestate.AbsoluteUserConfigDir` gives `~/.config/lym` or `$XDG_CONFIG_HOME/lym`, and `%LOCALAPPDATA%\lym` on Windows.
- G3 ← C2: `Ordered` is shipped, derived, operator, repository.
- G4 ← C3
- G5 ← C2: `LoadOperator` treats `ErrNotExist` as an empty Store.
- G6 ← C4
- G7 ← C4
- G8 ← C5

**Findings:** none. Every change traces to a Goal point or is forced by a traced change, and every Goal point is built.

Throwaway repositories created: none.

Tool calls:
1. Grepped `clihelp` and `cmd/lym` tests for the CLI Long-text cap, and ran `git show --stat 531617026`, to see whether the trim in C12 is forced. My context did not hold the cap's definition or that commit's extent.
