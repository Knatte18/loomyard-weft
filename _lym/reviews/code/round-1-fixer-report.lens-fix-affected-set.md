```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the set searches behind F1, F2, F6 and F7.

**Findings**

1. **LOW, F6 set not fully covered.** `internal/farmserve/dial.go:184` still says "with the packages the caller named before", though the remembered list now holds the language's own packages. The fix reworded `dial.go:34`, `dial.go:73` and `doc.go:153` but missed this fourth site. The wire-side docs describe the same Hello field the same way: `internal/farmwire/doc.go:77` ("of those its caller named before") and `internal/farmwire/messages.go:55` ("of those its caller named on an earlier connection"). Evidence: grep for `caller named` and `named in its last` over `internal` and `docs`.

**Set searches that came back clean**
- F2: `errorWord` and `lastErrorLine` have no users beyond `failurereport.go`, so the narrowed regex reaches no other caller.
- F7: no other doc states "first lines of output" or "log holds the cause" as the only fallback. `internal/gatecli/doc.go:768` already describes the silent-run error line. `docs/research/farm-dotnet-live-trial.md:85` quotes the old report line as a dated observation, which is fine for a study.
- F1: the study's outcome appears only in its own preamble and in `docs/research/README.md`, and both were updated.

**Unchecked:** F3, F4 and F5. Their sets are single tests or one function, and the fixer's red-checks cover them.

**Throwaway repositories created:** none.

**Tool calls**
1. A grep for the "caller named" phrasing over `internal` and `docs`, because my context held only the three sites the review named.
2. A grep for the `errorWord`/`lastErrorLine` users and for the unparsed and log-fallback wording, to cover the F2 and F7 sets.
3. A grep for `farm-dotnet-live-trial` and `libunwind` mentions, to cover the F1 set.
