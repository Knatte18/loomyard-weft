---
round: 3
focus:
  - "internal/heddleengine/render.go, the doc comment of Renderer.read: does each claim match the code? The record's rulings arbiter-r1-ce343d and parent-f673c6 ask for the comment to drop 'such a read saw the old store or the new' and to say a whole read can also see a Bolt pull's mid-replay checkout (origin's heddle.json before the local commits are re-applied) and a heddle.yaml caught mid-rewrite, which drops the override layer, with no new lock and no code change."
---
