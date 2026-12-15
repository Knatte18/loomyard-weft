```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set for sibling or twin sites it missed (lens fix-code-consistency). No findings.

Findings with a set premise, each rerun:
- **F1 (`orchengine.Creel` implementers):** `MailReadAt` is implemented in `internal/orchcli/creelseam.go`, `internal/orchcli/fakecreel_test.go` and `internal/orchengine/fakecreel_test.go`. The fix adds `MailWithdrawn` to all three. `scriptedCreel` embeds the orchcli fake, as the review said. No other implementer exists.
- **F2 (abort sites):** `toIdle` calls that can leave a `DeferRefusalSent` refusal unread are only the two early aborts in `tickHandoff`, and both now go through `abortHandoff`.
  - The call at `watcher_replies.go:73` is the soft `deferred` abort. It never holds a refusal, since a refusal is posted only for a non-soft cycle.
  - The other `toIdle` calls sit in the clear, compact and reload phases, which run after the note gate passes. By then `settleDeferRefusal` has settled the refusal or `startClearing`/`startCompacting` has begun the next phase.
- **F4 (the wrong turn-end reason):** a repository-wide search for the old wording finds one remaining match, `internal/creelengine/doc.go:194`. It correctly describes the Stop hook handing mail out, and it makes no claim about a turn end. The `settleDeferRefusal` doc comment, the test comment and `summary.md` now agree on the new reason.
- **F5 (`assertRefusals`):** no other test asserts the `defer was refused` prose.

Calls made:
1. Searched all `.go` files for `MailReadAt` implementers, for the old turn-end wording, and for `toIdle` call sites. Context held only the parts of `watcher.go` I was shown, not the other files' `toIdle` calls, nor any other `Creel` implementer or the stale-wording matches.
