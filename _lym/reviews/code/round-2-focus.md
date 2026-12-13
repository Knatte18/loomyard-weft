---
round: 2
focus:
  - "The green rule for a source-scope fixer, in the FixScopeSource string of fixScopeRules in internal/burlerengine/prompt.go: does it give a gate call that can be run as written when the fix changed no Go package (a stencil, Markdown or config file only), and on a hub whose scoper is python, dotnet or typescript? The darn recipe (contracts/recipes/darn-recipe.yaml) and the hardener recipe (contracts/recipes/hardener-recipe.yaml) run fix-scope source on any hub. Check the call it names against what internal/gatecli/doc.go says each scoper does with explicit targets and with none, including whether the guard tests run in each case."
  - "Do the fixScopeRules doc comment in internal/burlerengine/prompt.go and the FixScopeSource bullet in internal/burlerengine/doc.go state the same green rule as the FixScopeSource string?"
  - "TestComposePrompt_FixScope in internal/burlerengine/prompt_test.go: weigh its assertions and its doc comment against the rubric's test-economy and test-meaning dimensions, namely whether the comment claims only what the assertions check."
---

The first two entries cover the green rule and the places that restate it.
The third covers the test that accompanies it.
