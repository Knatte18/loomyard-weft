```yaml
lens: fix-consistency
outcome: reported
```

Checking the fix change set for agreement with its surroundings (fix-consistency): no findings.

I checked these against the changed text:
- **"Keep their zones" wording:** a search of `internal`, `docs` and `pattern` found no copy of the old claim left. The `kwinplace` package doc and the `retile` help still agree with the new field docs.
- **`Regrid` doc:** the new opening and untouched case match the rest of that comment and the `len(members) == 0` return.
- **Change description:** the zone order it now states matches the three tests (`w60,w1`; `w1,w60,w61`; `w2,w60`). The tests it newly names exist.
- **Test comments:** the integration file header and the `seedOtherHub` and `writeOtherHub` docs agree with the code.
- **Shared machine record:** the new tests write under the `XDG_STATE_HOME` that `Main` redirects, which `PATTERN-test-isolation` describes.

Tool calls:
1. One `grep` over `docs`, `pattern`, non-test sources and `PATTERN-test-isolation.md`, because my context had searched only `kwinplace`, `reedcli` and the change description for twin wording, and had not read the isolation rule.
