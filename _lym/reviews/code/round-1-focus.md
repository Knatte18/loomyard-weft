---
round: 1
focus:
  - "internal/shellguard/interpreter.go, fileWriteCallPattern: which ordinary write forms in the covered languages does it match or miss, such as an open whose path argument holds a nested call or parenthesis, a keyword mode, a mode like r+, or a Perl open without parentheses; and do the comments in doc.go and rows.go state those limits correctly?"
  - "internal/shellguard/interpreter.go, inlineScriptFlagPattern and interpreterWritePattern: does each covered interpreter's inline-script, heredoc, here-string and pipe route match (flag letter case included, path-prefixed and wrapped interpreters, shell -c scopes), and which everyday read-only or script-file commands are falsely denied?"
  - "The goal also asks to check that a subagent's brief or settings carry the no-shell-edit rule: does the guard's hook reach subagent tool calls, and do the briefs or steers a subagent receives state the rule, the new interpreter route included?"
  - "Other statements of what the shell-edit row refuses (specs, docs, stencils, steer and notice texts, settings-golden.json): do they all agree with the new behaviour, and do any overlap or conflict with the python row?"
  - "internal/shellguard/publish.go and rows.go: is the move of the publish row code behaviour-preserving, with no change beyond the move and comment reflow?"
  - "_lym/landing/summary.md and the commit message: does the diff bear out each claim, and does the Merge danger call fit a guard installed for every session?"
---

Seed pass. The entries come from a read of the diff and the decision record; none is a verdict.
