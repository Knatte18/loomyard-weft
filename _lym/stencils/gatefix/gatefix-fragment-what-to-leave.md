<!-- This is the rule every gate fixer follows on which failures to leave: those whose fix would change a decision.
     It is one list item, so an includer puts it inside its own list of rules.
     gatefix-fragment-fix-rules includes it for the fixers that change code,
     and the job bodies of the Discussion and plan fixers include it directly.
     It declares no marker and no engine block.
lym-stencil: sha256=fa8766fe8abc2f5f8de95bebb2f542f6ba982c4ed46a988d8269acde23ea8005 build=47abf96d228305f5459b16602b6a8fa83878b4c5 time=2026-12-18T13:19:14Z -->

- Leave every failure whose fix would add, remove or change a decision, an acceptance criterion, a PATTERN change, a card or a card's scope, or a test's intended assertion, or that needs a choice the decision record, the plan or the card does not make.
  Name each one you leave in your reply, with why.
