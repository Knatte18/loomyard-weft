```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I checked that the fixes cover every member of each set a finding's premise names.

**Findings left unchecked:** none of the set-premise findings (F1, F2, F3, F4, F6, F7, F8, F10, F13, F14, F15, F17, F18, F19, F22, F23, F25, F28). The others name a single site. F5 is not the fixer's.

**MEDIUM: `internal/farmlisten/socket.go`, `serveClient` (F15 and the new `farmlisten/doc.go` sentence).** A farm lost after the grant but before the run request arrives still ends as a no-verdict attempt, not a refusal.
- The fix covers only the `relay.start` failure branch. The earlier select still has `case <-relay.done(): client.finish(nil)`.
- `relay.done()` closes there when `hub.drop` closes the relay, so nothing has run.
- The buffered `FrameRunCancel` makes `FarmLease.Run` return `(false, nil)` through `end.lost`. `runFarmAttempt` then records "the farm run ended with no result" and prints the rerun line, instead of falling back.
- The window is real: between the grant and the run request, the caller reads the identity and excludes and renders the commands, which may run `go list`.
- When the start message and `relay.done()` are both ready, the select picks at random.
- This is the same set as F15's premise (a lost connection before anything ran counts as a pre-run failure).

**LOW: `internal/gatecli/farmroute.go`, `farmRoute` and the new `doc.go` sentence (F1).** Only the Go-scoper form of red-first is kept local.
- The C# form sets `run.checkoutRoot` (`internal/gatecli/redfirstdotnet.go:123`) to a temp checkout on this machine and passes the project's absolute path inside it as `{targets}`. It adds no `-overlay`.
- `farmRoute` does not look at `request.checkoutRoot`. A tier of that key that counts `go-json` would go to the farm with the checkout's tree, but `{targets}` still holds this machine's absolute path, because `farmRunRequest` rewrites only dirs and env values.
- vstest tiers stay local through the counter check, so only a non-vstest tier under the dotnet scoper is exposed.

**No further gaps found:**
- **F2:** the runner mode word has one declaration.
- **F25:** the crash-signal list has one copy.
- **F3 and F23:** no bare config key or "every farm" wording is left.
- **F6:** `TierCommand.Env` has no remaining user.
- **F8:** both widened pins carry trailers.

Tool calls:
1. Grepped the `testRequest`, `checkoutRoot` and `args` sites and read part of `redfirst.go`; the context held only parts of the red-first path.
2. Grepped the runner mode word and crash signals across the packages; the context had no repository-wide search after the edits.
3. Grepped added lines for bare config keys and multi-farm wording; the context had no such search.
4. Grepped `internal/farmserve/dial.go` for per-redial logging; the file was not in context. It logs only at Info there, so that is not a finding.
