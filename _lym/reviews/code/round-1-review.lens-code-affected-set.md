```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **Login-replaced death cause removed** (`DeathCauseLoginReplaced`, `ErrAgentDiedOnLoginReplaced`, `LoginFileReader`, `endedOnLoginReplaced`, `deathCause()`): covered.
   - A repo-wide search for the names finds nothing left in code, tests, docs, stencils or `pattern/`.
   - `DeathCause` is still passed along as a plain string by `shuttleengine/brokered.go:452`, `loomcli/brokerrun.go:555`, `strandbroker/client.go:140`, `strandbroker/rundir.go:77` and `shuttlecli/run.go:196`. None of them branches on the removed value.
   - The help text at `shuttlecli/run.go:89` already names `api-error` only.
   - A `login-replaced` value from an older binary would reach `diedError` (`shedadapters/multillm.go:241`) and map to plain `ErrAgentDied`, which is sound.
   - The `Result` comments (`run.go:289-293`) and `shuttleengine/doc.go:229-230` match the new behaviour.
2. **`tenting.EndedOnReplacedPath` removed, with `replacedPathLine` and `withoutSpace`**: covered. No caller is left, and the package doc sentence is gone.
3. **`shedadapters` wraps removed**: covered. Both doc comments, the package doc and both test tables follow. No classifier or doc elsewhere names the error.
4. **`restartAheadOfLoginExpiry` and `restartIdleSession` removed, with the relaunch kind, its line and the watch fields**: covered.
   - `Wait` calls `restartOnTentingChange` at `wait.go:449`, and `relaunchSpec` handles every remaining kind.
   - The comment at `accountrelaunch.go:273` still holds, as do the record fields at `rundir.go:202-206`.
5. **`LoginRenewer` narrowed to `RenewLogin`**: covered. Its implementers are `Claude` and `switchFakeEngine`, and both compile. `LoginKeeper` (`accountkeeper.go:100-109`) and its caller (`beamcli/dobbyprime.go:57-61`) are untouched and correct.
6. **`login-held.json` loses `expiresAt`**: covered. `readHeldLogin` is the only reader. It ignores an older record's key, which fits `PATTERN-tolerant-records`.
7. **Signatures of `renewalAccount` and `rememberHeldLogin`**: covered, every caller updated.
8. **Docs on who renews ahead of expiry**: covered.
   - `docs/overview.md:1089-1091`, `beamcli/doc.go:331-333`, `dobbyengine/doc.go:737-740`, `claudeengine/doc.go:255-271` and `agentpolicy/grants.yaml:11-16` all agree with the code.
   - `docs/research/claude/token-refresh-margin-2026-12-11.md` still names `loginrestart.go` as a renewer (line 15) and says "both files" (line 82). `PATTERN-research-preamble` keeps a report's body as it was. The study stays `open` and its question still applies to the dobby, so this is no finding. Its index entry (`docs/research/README.md`) stays true, since `loginRenewAhead` is still 15 minutes in `dobbyengine/logins.go:22`.
9. **Rule documents, stencils and commits**: covered.
   - No `PATTERN.md` entry or `pattern/` background describes the removed paths. No PATTERN change is declared and no stencil is touched.
   - The range carries no `Pattern-Departure:` trailer, and none is needed.
   - The `Loosened-Check:` trailers cover every test row and assertion the diff removes.

`go vet` on the five changed packages, test files included, reported nothing.

**Findings**

None.

**Tool calls (3 of 6)**

1. Read `docs/overview.md`, `beamcli/doc.go`, the `LoginKeeper` interface and `claude-accounts.md`, and searched for users of the renewal interfaces and `DeathCause`. My context held only one-line hits for these.
2. Searched the code, docs and `pattern/` for prose on tented logins and login restarts. The earlier searches used narrower wording.
3. Read the end of the refresh-margin study and its index entry, the log for the study and `loginrestart.go`, and ran `go vet` on the changed packages. The earlier output with the study's end was cut off, and nothing had shown that the callers compile.
