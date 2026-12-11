```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set lens. I traced what each change in the diff forces outside its own lines and found no defects.

**Per change, the set found and whether it is covered:**

1. **`probeScript` now walks beneath a guarded directory**, a behaviour change in `internal/tenting/tenting.go:89-188`.
   - `Check`, `tenting.go:574`, runs it, and `writableOf` (`tenting.go:647`) still keeps output to paths the caller passed in, since the script prints the guarded path `$p`, never an entry beneath. Covered.
   - The only reader of `Check.Writable` outside the package is `checkSessionStart`, `internal/shuttleengine/tenter.go:261`. Covered.
   - That function is reached by `launchWithTenter` (`tenter.go:235`), `TentingChanged` (`tentingrestart.go:75`) and `tenterAcceptsRestart` (`tentingrestart.go:161`). All three share the one refusal message the diff changed. Their docs speak of "a guarded path the session could write or redirect" (`tentingrestart.go:54,88,153`), which is still true. Covered.
   - `orchengine/doc.go:262` and `tenter.go:2,101,212,250` describe the outcome only generically and stay true. Covered.
   - `Check`'s own doc (`tenting.go:556-558`) and `probeScript`'s doc were updated in the diff. Covered.
   - The `shuttleengine` package doc at `doc.go:67-72` was updated; its line "The error names each such path" still holds, since the error names the guarded parent. Covered.
   - The research report outcome (`llm-code-run-unconfined.md:24-30`) and its `docs/research/README.md:352-358` entry were updated together. Both keep `status: open` with "Outcome: open;", so they agree as PATTERN-research-preamble requires. Covered.
   - A search for other statements of the old gap ("its own path", "not detected", `hooks/pre-commit`, "probe" in docs) found none left. Covered.

2. **Refusal text gains ", or a file or directory beneath"** at `tenter.go:262`.
   - Its assertion, `tenter_test.go:160` `wantErrText`, checks substrings ("/opt/lym/bin, "+pluginTree, the grants path, "read_only", "tenter approve"). All of them are still present. Covered.
   - PATTERN-refusal-way-forward binds only `internal/webster*`, `internal/shed*` and `internal/loom*`, so `shuttleengine` is outside it. Not applicable.
   - The way-forward steps name no denied form. Covered.

3. **Test `TestConfinement_CheckProbesWrites`** has a new deep-path row and a new doc line.
   - It stays tier 1 and parallel, with no new test function. Nothing outside it is affected.

4. **Rule documents, stencils and the commit message.**
   - No stencil or spec changed, and no PATTERN entry is declared for this round. Nothing to land.
   - Commit `f119ae9` carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and the diff loosens no existing assertion. Nothing to judge under those bullets.

**Findings:** none.

Outside my lens, for the handler: I could not check whether the `read_only` way forward works when the write grant sits beneath the reported directory. It depends on how tenter's policy ranks a `read_only` entry against a more specific write grant, and no tenter is installed on this machine to look at.

**Tool calls:**
1. A grep for other statements of the probe's reach ("own path", "not detected", `hooks/pre-commit`); the manifest had not searched for leftover docs.
2. A grep for "write or redirect" across code and docs, to find every doc and message describing the refusal; the manifest lacked them.
3. A grep for readers of `.Writable` and callers of `checkSessionStart`; the manifest had not covered the callers in `tentingrestart.go`.
4. A read of `tentingrestart.go:45-175`, for how often the restart paths run the session check and what their docs claim.
5. A grep for "probe" in `internal/tenting/doc.go` and `docs/`, to find any other doc describing the probe.

I created no throwaway repositories.
