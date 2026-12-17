```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points, under the code-scope lens.

**Decisions (goal points; the record has no `Added after Discussion` entries)**

- **G1:** Every refusal of a shortname that two hubs read (`internal/hubregistry`, `internal/sandboxhub`) gives the full way forward: which paths clash, what removes the extra one, and that the operator takes that step.
- **G2:** When an existing `lym` verb clears the clash, the refusal names it.
- **G3:** No new verb, and no agent gains a way to delete a hub.

**Per change**

- **C1** `internal/hubregistry/hubregistry.go`: `SharedShortnameWayForward`, `SharedShortnameRefusal`, and `Lookup` using them. Traces to G1, and to G2 by stating that no verb clears the clash.
- **C2** `internal/hubregistry/hubregistry_test.go`: the shared-shortname row checks the full text. Forced by C1.
- **C3** `internal/testkit/creelfake/hubs.go`: the fake's `Lookup` uses the shared text. Forced by C1; the fake mirrors `Records.Lookup`, and creelengine tests assert "distinct shortnames".
- **C4** `internal/sandboxhub/sandboxhub.go`: the `RunMayWrite` refusal names both paths, the operator's step, and `lym creel inbox` for recording the kept hub. Traces to G1 and G2.
- **C5** `internal/sandboxhub/sandboxhub_test.go`: the `TestRunMayWrite` rows check the way-forward text. Forced by C4.
- **C6** `internal/sandboxhub/judge.go`: `Judge` and `judgeCaller` pass `ErrUnresolved` through without appending their own way forward. Traces to G1, so the record's way forward is the only one. Part of its effect, on the zero-hub refusal, traces to nothing (F1).
- **C7** `internal/peercli/link.go`: `hubToLink` uses the shared text and lists hub paths. Traces to G1, reading "every refusal" as covering sites beyond the two packages in parentheses. The switch to hub paths traces to G1's "which paths clash".
- **C8** `internal/hubview/pages.go`: new way forward on the "Two hubs of one shortname" page, plus a gofmt realignment in commit 0fecac0. Traces to G1 under the same reading.
- **C9** `internal/slackengine/keeper.go` and `keeper_test.go`: new way forward in `adopt`, with the test updated to match. Traces to G1 under the same reading. It is only partly built (F2).

**Per decision**

- **G1:** built by C1, C4, C6, C7, C8 and C9. C9 is partial.
- **G2:** built by C1 and C4. Every refusal says no lym verb removes a hub or changes a recorded shortname. C4 names `lym creel inbox` for recording the hub that is kept. No existing verb clears the clash: `internal/fabriccli/shortname.go:45` refuses to change a recorded shortname.
- **G3:** holds. The diff adds no verb and no deletion path.

**Findings**

- **F1 — LOW, scope.** Location: `internal/sandboxhub/judge.go:92-95`.
  - The new pass-through matches all of `hubregistry.ErrUnresolved`. That also covers the zero-hub refusal (`internal/hubregistry/hubregistry.go:151`), not only the shared-shortname one.
  - So for a target shortname no hub records, the diff drops "way forward: name a hub this machine records under that shortname". The goal covers only refusals of a shortname that two hubs read.
  - `ErrUnresolved` cannot tell the two cases apart (`hubregistry.go:34-43`), so this follows from how the change was built, but it is not asked for.
  - The summary describes the change only for the shared case: "a clash in the caller's or target's shortname got a second, wrong step".
- **F2 — LOW, scope.** Location: `internal/slackengine/keeper.go:216-220`.
  - G1 asks the refusal to name "which paths clash". This one names only the other hub's path (`strings.TrimPrefix(holder, heldByHubPrefix)`), not this hub's own path (`k.geom.HubPath`).
  - So the operator is told to keep "the hub in use" without both paths of the clash.
  - The hub view page (`internal/hubview/pages.go:175-177`) and the shared text (`hubregistry.go:54`) list every path.

Tool calls: none. No throwaway repositories were created.
