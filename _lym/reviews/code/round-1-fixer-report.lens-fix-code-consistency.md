```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked the fix's change set for agreement with its sibling docs, comments and patterns.

Findings whose set I left unchecked: none. F4 covers a single line and has no set.

1. **MEDIUM**: the F1 change to `forAgent` (empty `login_file` inside a tent) is missing from its twin in the `internal/shuttleengine/doc.go` package doc.
   - Line 192 still says "A start inside tenter then fills them with the confined config directory and the real login file of its account."
   - The nested-start paragraph (around lines 211-215) names only the replacement: "An empty directory fills `account_dir` there". It says nothing of `login_file`, so line 192 is now false for a nested start.

2. **MEDIUM**: the new second exception in `pattern/PATTERN-lym-files.md` ("The other is the empty file…") contradicts two lines of the same file that the fix left unchanged.
   - Line 3: "temp via `lymtemp` bar host stage dirs in `lym-host`" names only one exception.
   - Line 171, the Rule: "never `os.TempDir()`".

3. **LOW**: `docs/research/tenting-dotnet-nuget-denied.md` and its index entry (`docs/research/README.md:411-412`) still say "open; nothing has yet acted on the study."
   - The study is about NuGet being unable to read `~/.nuget/NuGet/NuGet.Config` inside a tent.
   - This change acts on that with the private home, where NuGet keeps its own config, and the `~/.nuget/packages` grant.
   - This is the same kind of staleness as F2, on a member of the set the review did not name.

4. **LOW**: the header of `cmd/lym/baretemp_test.go` (lines 1-4) still says no Go file outside the temp owners creates a temp file directly in the bare system temp directory, and that creation goes through `lymtemp` or `tempdir.Make`. The new `allowedBareTemp` entry for `internal/tenting/tenting.go` makes that untrue.

5. **LOW**: the `AgentConfinement` doc comment in `internal/shuttleengine/tenter.go` (lines 92-95) still says a start inside a tent takes only an empty directory for the account's. It also says `account` answers the config directory and real login file the start runs on, with no word that the login file is replaced there.

Outside my lens: `emptyLoginFile`'s comment says the file is "not under lym's temp root", but `os.CreateTemp("")` follows `TMPDIR`. A caller whose `TMPDIR` is a `lymtemp` run or session directory would put the file under the granted root.

Tool calls (4 of 6):
- grep for login-file and stand-in wording in docs and code: my context showed only the reviewed files.
- grep for `tmpdir` and temp-directory rule sites: same reason.
- the preamble and index entry of `tenting-dotnet-nuget-denied.md`, and a list of research reports touching this change: neither was in context.
- spans of `shuttleengine/doc.go` and `shuttleengine/tenter.go`, and the head of `PATTERN-lym-files.md`: my context held only single grep lines or none.

I created no throwaway repositories.
