```yaml
lens: fix-affected-set
outcome: reported
```

Findings, by lens fix-affected-set:

1. **LOW** — `internal/farmserve/doc.go:92-94` (the package doc paragraph on a Go distribution the caller sends) is stale after F2 and F10.
   - It does not say that a distribution without `bin/go` is refused.
   - It does not say that a version directory without `bin/go` is replaced.
   - It does not say that the next start removes the `.incoming-*` staging directories an earlier server left.
   - It still describes only "takes its version's name there" and the regular-files-and-directories bound.
   - Evidence: the new `storeGo` doc and `removeGoStaging` at `provision.go:454-470` and `:406`, against `doc.go:92-94`, which has no mention of either.

2. **LOW** — `internal/farmwire/doc.go:62-63` says the stream is "ended by an empty FrameGoEnd frame". F1 added a case where the caller sends no end frame and closes the connection instead.
   - The wire contract text does not name that case. `farmlisten/provision.go`'s doc does, so this is only a cross-reference gap.

Searches with no gap:
- **F1 and F8, callers:**
  - `writeGoRoot` and the `FrameGoEnd` send have a single non-test caller, `(*hub).provision`.
  - `provision` has a single caller, `accept.go:130`, now guarded by `takesProvision`.
- **F2, go-binary checks:** the binary path is built only by `goBinaryOf` and `goBinaryIn`. `goVersions`, `storeGo` and `runner.go:183` agree on what counts as a kept version.
- **F10, staging pattern:** `lymdirs.FarmGoIncomingPattern` has two users, `openGoStream` and `removeGoStaging`.
- **F15 and F16, docs:**
  - `docs/overview.md:1019` already states the provisioning and `gate.farm.packages`.
  - `farmlisten/doc.go:36` ("held but given no lease") still holds with F8.

Not checked: the F11, F9 and F14 sets, which are single-site changes.

Calls made:
1. grep for `FrameGoEnd`, `.provision(`, `writeGoRoot(`, and the `goBinaryOf`, `goBinaryIn` and staging-pattern users, because my context held no caller sets.
2. grep of the doc files for provisioning phrases, because my context held none of them.
3. sed of `farmserve/doc.go`, `farmwire/doc.go` and `docs/overview.md`, to read the matched passages.
