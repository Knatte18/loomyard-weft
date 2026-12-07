```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's changed functions and branches for correctness (lens code-correctness).

**Functions and branches, with the case I ran:**

- `benchPairAdmitted`, profile check (`internal/fabriccli/roleguard.go:178`):
  - `run.Profile == "driver"` with recipe darn: `slices.Contains` is true, so the code goes on to the prime and batten checks. Correct.
  - `run.Profile == "research"`: true, which matches the old behaviour. Correct.
  - `run.Profile == ""`, for a record written before profiles existed: false, so the function returns `false, nil`. Correct.
  - `run.Profile == "light"`: false, so the pair is refused. Correct.
  - `found == false`: the function short-circuits to `false, nil` before it reads the profile. Correct.
  - Recipe not darn, with the driver profile: false. Correct.
  - `ReadRunUsageRecord` fails: the error goes back to the caller unchanged, as it did before the diff. Correct.
- `benchPairProfiles` (`roleguard.go:165`) is a package-level slice of two constants. Nothing in the code changes it, and only `slices.Contains` and `strings.Join` read it. Correct.
- `benchPairWayForward` (`roleguard.go:287-291`), with `taskSlug="slug"`: the clause renders as "…on a run with profile research or driver adds and removes its own bench pairs itself: a slug of the form slug-b&lt;N&gt; such as slug-b1…". The format verbs and the four arguments line up as before. `strings` and `slices` are already imported (`roleguard.go:13-19`). Correct.
- `isBenchPairPath` and `injectedPathsAreOwn`, for the push of a bench pair from a driver run: both go through `benchPairAdmitted`, so the driver profile is admitted on the same terms as research. Only their comments changed. Correct.
- `template.yaml`, the `driver` block (`internal/runprofile/template.yaml:106-110`): it has the same shape as the `research` block, with writer `sonnet[medium]`, `report_dir` `docs/research`, drift off and the same `loom.code` bounds. The YAML is valid with consistent indentation. `TestTemplateDarnOnlyProfiles` pins the block (`runprofile_test.go:249`). Correct.
- `DriverProfile` (`internal/runprofile/runprofile.go:61`) is the string constant `"driver"`, and it matches the template key. Correct.

**Findings:** none.

**Tool calls:** none. The diff pieces and the guard code read in the manifest covered every case.

**Throwaway repositories:** none created.
