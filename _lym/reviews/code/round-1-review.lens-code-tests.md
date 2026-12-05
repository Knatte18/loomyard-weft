```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests that one broad test could hold.

**Critical behaviours and the tests that pin them**

- **`--set key=""` stores the empty string instead of the two characters `""`.** This is the fixed bug, and a break writes a wrong config value.
  - Pinned by `TestDispatchSetProfiles`, row "a dotted key set to two double quotes holds the empty string" (`internal/configcli/configcli_test.go:1468-1472`).
  - With the old code the value gets the tag `!!str` and the text `""` (`internal/yamlengine/set.go:549` with `scalarSetTag` at `set.go:324-342`). That is written as `lenses: '""'`, which does not contain `lenses: ""`, so the row would fail if the fix broke.
- **`--set key=''` stores the empty string.** This is the same fix for the single-quote spelling.
  - Pinned by the row "a dotted key set to two single quotes holds the empty string" (`configcli_test.go:1473-1477`).
  - With the old code the file would hold `lenses: "''"`, which does not contain `lenses: ""`, so this row would also fail.
- **The rewrite reaches every `--set` path**, including template keys and open-map keys as well as JSON entries. These need no test of their own.
  - The rewrite sits in `parseSetFlags` (`internal/configcli/configcli.go:222-224`), and `dispatch` sends every `--set` value through it (`configcli.go:547`).
  - The JSON-entry rows reach that shared point, so a break there fails them too.
- **The `strings.SplitN` to `strings.Cut` refactor** changes no behaviour. The existing rows of `TestDispatchSetProfiles` already pass `key=value` pairs and refusals through it.

**Narrow tests the diff adds**

- None. The two new cases are rows in the existing broad table test `TestDispatchSetProfiles`, not new tests. They pin two different input spellings of the fixed bug, so neither duplicates the other.

**Findings**

- None.

**Tool calls**

- None. The inherited context already held the diff, the test table, `parseSetFlags`, `dispatch`, `setShapedValue` and `scalarSetTag`.

**Throwaway repositories**

- None created.
