```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the F2–F5 change set. I found two LOW findings and no higher.

1. **LOW** — `internal/orchcli/rules.go:44-45`, the `--help` Long text.
   - It says "the next rules write removes that entry, and a new entry takes its render order."
   - F4 made the takeover carry the legacy entry's condition too. The applyOrchRules doc comment now says "order and condition", but this paragraph and the closing paragraph at lines 52-54 name only the order.
   - A reader of `--help` doesn't learn that a `--when-tracks` condition carries over.

2. **LOW** — `_lym/landing/summary.md:14`.
   - It says "the new entry takes its render order".
   - After F4 it also takes the condition, so the change description is stale on that point.

Neither is a contradiction, and F3, F5 and the `Blast radius` change agree with their surroundings. `grep` over `internal/orchcli`, `contracts/orchrole` and `internal/heddlecli` found no other twin of the render-order wording.

I did not count `summary.md:3` ("Every rule now stands once") as a finding. The review's F1 holds it for the parent, as a `decision`-class finding.

Tool calls (1 of 6):
1. `grep` for "render order" and "takes over" in `internal/orchcli`, `contracts/orchrole` and `internal/heddlecli`. My context held `rules.go` but not the sibling docs and help text in other packages.

I created no throwaway repositories.
