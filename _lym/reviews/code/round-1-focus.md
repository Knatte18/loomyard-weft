---
round: 1
focus:
  - "internal/loomshed/verifygate.go NewVerifyGate: the dirty check now runs ahead of both lints and the command read. Settle which sites and forms use this gate, whether any arrival that passed or failed differently before now changes verdict, how it relates to the dirty verdict from verifytree.Verify, and whether the doc comments still describe the order."
  - "Comment lint base agreement: compare internal/gatecli commentLintBase (parentMergeBase) with the base each loomshed gate lints from, the darn form and the other forms. Settle whether `lym gate test --gate <key>` lints from the same commit for every key that declares a comments lint, including after a parent merge, and what a key whose gate lints a narrower range now reports."
  - "internal/gatefixer frame section on comment line findings: trace every report a cold fixer can receive (loom, webster, weaver, card fixer) and settle whether each comment lint report names the `--base` the frame tells the fixer to use."
  - "Answer-key coverage of writer prompts: the board entry asks to name `lym loom lint-comments` with the gate's base in the cold fixer prompt and in the writer prompts of gated rows. Settle whether findings text alone delivers that for every gated row, and how each other `What to do` bullet is met."
  - "contracts/stencils/webster/webster-body-verify-fix.md is shared by the fork fixer and the cold fixer. Settle whether the new commit, time budget and unlisted-failure rules read correctly for both, and against every report shape the body describes (dirty paths, run-level entry findings, failing identities). Check the same unlisted-failure rule in gatefix-body-darn.md against its rule to leave the worktree clean, and against the other gatefix bodies the shared frame now covers."
  - "Time budget: for each caller that sets PromptInputs.Timeout (internal/gatecli/detachfixer.go, internal/loomcli/gatefixer.go, internal/weaverengine/verify.go, internal/websterengine/verifyfixer.go), settle whether the stated value equals the timeout that stops that spawn, including defaulted or zero config and re-attach, and whether any other RenderPrompt caller was missed."
  - "Tests and trailers: check the changed TestVerifyGate_RoundScenario first round against the Loosened-Check trailer, and check the Root-Cause trailer against the diff."
  - "Docs and change description: settle whether any repository doc or spec that states the verify gate's order or the `--gate` lint bases was left stale, and whether _lym/landing/summary.md claims and its Merge danger lines hold against the diff."
---

The diff touches three surfaces that must agree on one thing, the commit the comment lint reads from:
the verify gate's findings, the `--gate` key's lint step and the fixer prompts.
