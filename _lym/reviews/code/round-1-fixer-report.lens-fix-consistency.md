```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set (agreement with siblings and twins).

1. **LOW**: `internal/loomengine/anomaly.go:36-39`, the `AnomalyTransientStop` doc comment, is an unchanged twin of text the fix rewrote.
   - It still says "A step loop re-steps it once. The Go driver re-steps only a git-transport or GitHub API stop with waits… It sends every other class to the tackler".
   - The F1 fix rewrote the same passage in `internal/loomcli/doc.go:18-22` and `friction-template-reflection.md:52-56`. Both now exempt `board-claim`, `agent-start`, `strand-lost` and `fixer-fork` of a Go-driven run from the loop re-step, and say the Go driver settles them within its bound.

2. **LOW**: `internal/sheddriver/doc.go`, the sentence F1 added ("The step loop of a Go-driven run re-steps none of the bounded transient classes") has stale siblings in the same comment.
   - Line 50, "any other transient error that outlived its re-step: the tackler decides", can now cover a bounded class that got no re-step: a `board-claim` with no `BoardSync` wired.
   - Lines 57-58, "every other class goes to the tackler", contradicts the bounded rows. That half predates this round, but the twins in `loomcli/doc.go` and the friction template now carry the carve-out.
   - The rule text at `driverules.go:324` has the same "outlived its re-step" wording. Only that unwired-`BoardSync` case reaches it with a bounded class.

I found no other disagreement in the status spec, change description, `shedverbs` docs, the prompt-driven driver stencil (its "failed twice" still holds for `llm` runs), the `boardengine` comments or `TestClassAndMark`.

Tool calls:
- grep over `pattern`, `contracts`, `internal` and `docs/overview.md` for re-step and mark-precedence wording: my context lacked the other sites that state those rules.
- `sed` of `internal/loomengine/anomaly.go` lines 28-45, plus a grep for transient class names: the grep above showed only two lines of that comment, and my context lacked other class-list sites.
