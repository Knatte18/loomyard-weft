```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked that each decision and acceptance criterion has a carrying card and a test that would fail if it broke.

**Findings**

1. **BLOCKING** (D1 re-exec, Card 5 step 5). A failed exec leaves a server with no listener and no lock, and the card still says it "goes on". Card 5 has `beforeExec` close "the listener, the HTTP server and the lock", then says "A failed exec is logged and the server goes on". `internal/selfexec/selfexec.go:89-98` runs `beforeExec` before `w.exec`. On failure it only calls `failed(err)` and returns, so nothing re-binds the listener or re-takes the lock. The server then serves nothing, and a second serve can take the free lock beside it. The way forward is one of two fixes:
   - make the `failed` callback end `Run`, and test that with a `CheckBinary` fake that calls `beforeExec` then `failed`;
   - or close the listener and lock only once the exec is certain.

2. **MEDIUM** (D1 `lym view open`, D2 launcher, Card 7). No planned test reaches `open` at all:
   - `runOpen`: the spawn, the wait that skips the previous token, and `handHub`'s POST with the cookie and Origin;
   - `WriteLauncher`'s owner-only mode, which guards the token.

   Card 5's `TestRun` rows never call `WriteLauncher`. Card 7's tests run only `serve` and the run-agent refusal, and Card 6 passes handed paths to `listHubs` directly, never through `open`'s `POST /hubs`. A launcher written group- or world-readable leaks the token, which breaks D2's whole boundary. It should get an assertion, for example a `WriteLauncher` row in `TestRun` asserting mode 0600 and the exact `/auth?token=…&hub=…` target.

3. **MEDIUM** (D3/D4 criterion "a fourth recorded hub reading the first's shortname", Card 6). The planned fourth hub is not a hub. `TestListHubs` makes it "a recorded hub directory … holding only a Bolt shortname record so no prime resolves". The record asks for a fourth recorded hub. The same no-prime directory also stands in for "a hub with an unreadable record", so one fixture covers both criteria. The picker and 409 assertions are therefore never shown for two live, readable hubs of one shortname, which is the case D4's refusal exists for. A `hubforge` hub (or `hubforge.CloneSecond`) whose Bolt shortname is rewritten through `fabricengine.WriteShortname` would carry the criterion.

4. **LOW** (D4 "template ships the Now layout", Cards 2 and 3). Card 2 ships the layout as `name: now`, and Card 3's validation refuses any name that is not `[a-z0-9-]+`. The record and `docs/design/gui/spec.md:44` name it `Now`, and the spec's URL is `/l/now`. The plan turns the record's layout name into the URL segment itself, so the tab reads `now` and an operator's `Now` is refused. Keeping the display name and deriving a lower-case segment would match the record.

5. **LOW** (D4 "filters through hx-push-url", Cards 3 and 4). Nothing prescribes an `hx-push-url` attribute. Card 3 says only that `PanelRequest` carries the query "so a panel's filter and sort can ride the URL", and the hubs panel has no filter. The record's Takes list names "filters through hx-push-url" as built here, yet no card builds it and no test reaches it.

6. **LOW** (D1 served-script mark, Card 4). `TestServer` never asserts the frame carries the hidden `#gone` line naming `lym view open`, or the `view.js` script tag. The mark is the only signal D1 gives that a page's server ended.

7. **LOW** (D4 redirect of `/`, Card 4). No `TestServer` row covers `GET /` redirecting to the first live hub, or its page when no hub is live.

8. **LOW** (D1 re-exec, Shared Decision reexec-identity). `KeepIdentity` comes from `LYM_VIEW_REEXEC` in the environment. Any shell that sets it makes a fresh serve keep the previous token, and no card states that bound. This fits the attack-surface rubric item more than coverage.

**Per decision and criterion**

| Decision or criterion | Card | Test |
|---|---|---|
| D1 tier1: one server, state file, second serve refused, idle exit | 7 | `TestViewServe_HoldsOneServerAndEndsIdle` |
| D1 tier0: run-agent refusal | 7 | `TestViewVerbs_RefuseARunAgent` |
| D1 handed paths kept, dev paths dropped, dev ports avoided, identity kept across re-exec | 5 | `TestRun` (fake `CheckBinary` only, see finding 1) |
| D1 `open`, spawn and launcher | 7 | none (finding 2) |
| D2 tier0: cookie, Host, Origin, `/auth`, `htmx-config`, CSP, headers, no `style` | 4 | `TestServer` |
| D3 tier1: live hubs, cause shown, picker, 409 | 1, 6 | `TestListHubs` (finding 3 on the fourth hub) |
| D4 tier0: template passes, three refusals | 2, 3 | `TestValidateLayouts` |
| D4 `hx-push-url` | none | none (finding 5) |
| D4 `/` redirect | 4 | none (finding 7) |
| D17 glossary line | 8 | review |

**Per critical branch**

| Branch | Test |
|---|---|
| Lock held: second serve refused | `TestRun`, `TestViewServe_HoldsOneServerAndEndsIdle` |
| Handed paths kept across a fresh serve | `TestRun` |
| Owner-only state file | `TestRun` |
| Owner-only launcher | none (finding 2) |
| Failed re-exec | none, and its behaviour is wrong (finding 1) |

Tool calls: I read `internal/selfexec/selfexec.go:76-104` to check whether `CheckWith` reads the environment after `beforeExec` runs and what it does on a failed exec. My context held only a summary of it.
