```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens on the `reed attach` positional-word refusal, read-only.

**List: each change and its affected set**

1. `reed attach` refuses any positional word (`internal/reedcli/attach.go:50`). The output is the JSON error `unknown command "<word>" for "lym reed attach"`, exit 1.
   - Go callers, all passing no word, covered:
     - `internal/termwindow/termwindow.go:148` and `:195`
     - `internal/vscode/config.go:237`
     - `internal/machinecli/start.go:396`
     - `internal/shortcutcli/shortcuts.yaml:6` and `:7`
   - Shortcut trailing words (`lym a help`, `lym s extra`) go to the last argv and are now refused there. `internal/shortcutcli/doc.go` and `docs/overview.md:1042` describe only the routing, so they still hold. `shortcut_test.go` uses fake leaves with `ArbitraryArgs`, so it is unaffected.
   - Tests that run the real verb pass no word, covered: `smoke_coldstart_test.go:84`, `smoke_warmpath_test.go:99` and `:208`, `smoke_test.go:231` and `:233`, `smoke_broker_test.go:909`, `docs/research/reed/typing-lag/typinglag_linux_test.go:685`.
   - Stencils and role text name plain `lym reed attach`, covered: `orch-template-compact.md:5`, `orch-role.md:324`.
   - Docs: `README.md`, `docs/overview.md:766-784`, `docs/sandbox-howto.md:151` and the reed, creel and shuttle suites are covered. **`tools/sandbox/SANDBOX-WEBSTER-SUITE.md:151` is not covered (finding 1).**
   - Rule documents: PATTERN-cli-cobra (the `Use` form and the interactive-handoff exception) and PATTERN-strand-broker still hold.
2. `internal/reedcli/doc.go`: agrees with the code. The comment in `cli.go` makes no claim about arguments. Covered.
3. `TestExitCode_UnknownModule`: the new row and the per-row `t.Chdir`. The cwd guard's subject list does not hold this file. The other mentions of the test are dated research data. Covered.
4. `docs/research/area-trial-lyt.md` and its index entry: preamble and index agree, and status `open` matches both. **The report body is not fully covered (finding 2).**
5. Commit message: the `Root-Cause:` trailer names the missing `Args` check, which the diff adds. There is no departure trailer. No PATTERN changes are declared, and no stencil is changed.

**Findings**

1. MEDIUM, class `consistency`, `tools/sandbox/SANDBOX-WEBSTER-SUITE.md:151`
   - Summary: the webster sandbox suite tells its reader to attach with `lym reed attach <guid>`, which the verb now refuses.
   - Evidence: line 151 reads "attach early (`lym reed attach <guid>`)". `internal/reedcli/attach.go:50` sets `cobra.NoArgs`, so that command now exits 1 with `unknown command "<guid>"`. Before the diff the word was ignored and the attach worked, so this diff breaks the step.
   - Fix: change it to `lym reed attach`, run from the run's worktree.

2. BLOCKING under the constraints section's rule that every PATTERN violation blocks (small in substance), class `design`, `docs/research/area-trial-lyt.md:177-178`
   - Summary: the report's body now records what a later code change did, which PATTERN-research-preamble leaves to the preamble and the index.
   - Evidence: the two lines say a positional word "did get past the help and attach; the verb now refuses one." `pattern/PATTERN-research-preamble.md` says a change that acts on a study updates the preamble and index entry "and leaves the rest of the report as it was". `docs/research/README.md` says a report "is not rewritten when the code changes; only its preamble follows what became of the study".
   - Scope: the parent's decision licenses correcting the false `--help` line and naming the operator's own client (lines 175-176). It does not ask for these two lines, and no `Pattern-Departure:` trailer explains them.
   - Fix: delete lines 177-178. The preamble outcome and index entry already state the refusal.

**Tool calls (2)**
- A search for shortcut uses with words, attach forms with words, and references to the changed test: my context's earlier search output was cut at 120 lines and did not show the webster suite.
- A read of `SANDBOX-WEBSTER-SUITE.md:143-158`, plus a search for other `attach <arg>` forms: to confirm the hit and check for siblings. No others were found.

No throwaway repository was created.
