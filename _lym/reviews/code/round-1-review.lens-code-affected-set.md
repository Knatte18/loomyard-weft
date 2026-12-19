```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I listed what reads or describes it and checked whether it is still right.

**Per change, its set, covered or not**

1. **`waitUntil` signature** (`internal/farmlive/support_test.go`, now `(t, what, dir, done)`).
   Its callers are in `ownuser_integration_linux_test.go`, `peerservice_integration_linux_test.go`, `releaseprobe_integration_linux_test.go` and `update_integration_linux_test.go`.
   A grep for calls without a directory argument found none, so every call site is covered.
   No `doc.go` in `internal/farmlive` describes the waits.
2. **Shape of `lockedBuffer` and the new `newLockedBuffer`, `waitFor`, `meetingsDir`; `stayLinked` turned into a method.**
   They are used only in `peerservice_integration_linux_test.go`, and every construction site moved to `newLockedBuffer`: the `newPeerMachine` diff hunk at line 103. Covered.
3. **Log level of the services under test raised from `info` to `debug`.**
   It is read only by these tests: `pushes()` counts `pushLine`, which logs at Info and still shows at debug. Covered.
4. **The new debug line in `peerservice` (`release.go:33`).**
   - The text is repeated in the `roundLine` constant of the test file and is found nowhere else in Go or markdown.
   - `lymnet/peerservice/doc.go` lists no log lines, so it is not stale.
   - The test copies the string by hand instead of sharing a constant across the module boundary. The test package cannot import an unexported constant, so this is the same as the existing `pushLine`. Covered.
5. **`awaitState`, and `start` / `WaitState` rewritten on top of it** (`lymnet/testkit/farmkit/farmkit.go`).
   - Callers across packages are the farmkit importers listed in the manifest. No caller signature changed and the failure messages are unchanged.
   - The `farmkit` package doc says nothing about polling.
   - PATTERN-network-module, line 55 of its background, names `lymnet/internal/watch` as the module's owner of file events, and farmkit uses it, so it fits.
   - PATTERN-test-isolation, line 240, describes farmkit only as running the real listener, which still holds.
   - PATTERN-gate-farm, line 20, is not affected. Covered.
6. **New `fswatch` import in the farmlive tests.**
   The background of PATTERN-network-module (line 55) makes `internal/fswatch` the owner of file events on the loomyard side, so the import fits. Covered.
7. **Commit messages and departures.**
   The one commit (d2456ce) has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. It loosens no assertion and fixes no bug, so none is needed. Covered.
8. **Declared PATTERN changes.**
   The directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`. Nothing to check.
9. **Stencil wording.**
   The diff changes no stencil. Not applicable.

**Findings**

None. Every caller, doc, rule and fixture that reads or describes a changed signature, output or behaviour is still consistent with the diff.

**Tool calls**

1. Grepped the farmlive call sites for a `waitUntil` call without a directory argument, the pattern docs and the farmkit doc for farmkit wait or poll wording, every Go and markdown file for the new and existing log-line strings, and the pattern backgrounds for the watch owners. The manifest held the diff and its definitions but not these readers.
2. Grepped `peerservice/doc.go`, the farmkit header, the farmlive `doc.go` and the network-module owner test for wording about polling, waits or log lines. These docs were not in the manifest.

I created no throwaway repositories.
