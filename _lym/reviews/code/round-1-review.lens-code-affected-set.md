```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on `5e97eba48..HEAD`, covering what the diff forces outside the lines it touches.

**Affected set, per change**

1. **New field `hubview.Options.Listen`, nil meaning `net.Listen`:**
   - Production constructor `serveOptions` in `internal/viewcli/cli.go:176` uses keyed fields and leaves it nil. Covered.
   - `Run`, the one entry point, sets the default before `listenForMode` uses it. Covered.
   - Test constructors `runOptions` and `runOptionsOver` leave it nil, and the two restart tests set it on both servers. Covered.
2. **New signature of `listenLoopback`:** its one caller, `listenForMode`, is updated, and no test or doc names the function. Covered.
3. **Production port behaviour, unchanged with nil:**
   - `docs/hub-view.md:28`, `:31`, `:106` and `:121` still hold. Covered.
   - `docs/overview.md:451-452` describes the packages at a level the change does not reach. Covered.
4. **Server construction rule, `PATTERN-hub-view`:** the guard in `cmd/lym/browserserver_test.go:27` looks for `net/http` server names, and the diff adds none. Covered.
5. **Port handling of the two restart tests:**
   - `docs/research/farm-new-cpu-gate-times.md` reports the failure of `DevServeKeepsItsOwnPortAndTheDevMarks` and lists looking at its port as next step 5. **Not covered**, see the finding.
   - Its index entry, `docs/research/README.md:301-302`. **Not covered**, same finding.
6. **Rubric checks on rules and trailers:**
   - No stencil changes, and my context shows no declared PATTERN changes.
   - The commit has no `Pattern-Departure:` trailer. The finding below is a departure that none explains.

**Findings**

1. **BLOCKING, `design`: the diff acts on a listed study but leaves its preamble and index entry unchanged.**
   - **Location:** `docs/research/farm-new-cpu-gate-times.md:3` (the preamble) and `docs/research/README.md:302`.
   - **Rule:** `PATTERN-research-preamble` says a change that acts on a study "updates the report's preamble and its index entry in the same change, and leaves the rest of the report as it was". The rubric makes a violation of a listed constraint BLOCKING.
   - **Evidence that the diff acts on it:** next step 5, at `docs/research/farm-new-cpu-gate-times.md:338`, reads "Look at the port that `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` frees and binds again, since that test failed in a lone gate." The board entry repeats the study's account of that failure at `:266-268`, and commit `46e22be33` fixes it.
   - **Evidence that it is stale:** the preamble has `status: open`, and its outcome ends "nothing has yet acted on the figures measured there". The index entry ends the same way. The diff touches only `internal/hubview/run.go` and `internal/hubview/run_test.go`.
   - **No gate catches it:** the background file says its check "cannot tell whether a status is still true".
   - **Fix:** in both outcomes, say that the hub view restart tests now hold their port across a restart (step 5), and that the other steps are not acted on. `status: open` can stay, since steps 1 to 3 remain. The index outcome must then still open with "open". Leave the rest of the report as it is.

**Tool calls**

1. A search for users of `hubview.Options` and the listen functions, other listeners, and docs that mention the hub view. My context had only Go hits from three directories.
2. A search of docs, patterns and code for the hub view's port and the two test names. My context had no doc hits.
3. The study's preamble, failure section and next steps, its index entry, and `pattern/PATTERN-research-preamble.md`. Call 2 showed the study names the fixed test.
4. Port and restart lines in `docs/hub-view.md` and `docs/design/gui/spec.md`, and hub view lines in `docs/overview.md` and three pattern files. My context lacked them.

I created no throwaway repository.
