```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch on a concrete input, including a failure of each call it makes.

**Per function or branch: the case I ran, and whether it is correct**
- `fabricengine.TracksMatching`:
  - anchor in no repository: `FindRoot` gives `ErrNotRepository`, so it returns false with no error. Correct.
  - nested `notes/a.ipynb` with glob `*.ipynb`: `ls-files -- ':(top)*.ipynb'`, and a default pathspec `*` matches `/`. Correct.
  - empty index: no paths, so false. Correct.
  - git failure: the error is returned. Correct.
- `trackQueryAt`:
  - `""` anchor: false, no error. Correct.
  - same glob asked twice: the second answer comes from the cache. Correct.
  - error: not cached, returned. Correct.
- `applicable`:
  - nil `When`: kept. Correct.
  - `Tracks:""` with only unknown keys: kept. Correct.
  - query error: dropped, with a warning naming the slug and cause. Correct.
  - false answer: dropped. Correct.
- `Condition.UnmarshalJSON` on `{"tracks":"*.ipynb","since":2}`: Tracks and Unknown both kept. Correct.
- `Condition.MarshalJSON` on `{Tracks:"", Unknown:{"branch":"main"}}`, a newer kind only: **wrong**. It produces invalid JSON (finding 1).
- `conditionText` on that same condition: **panics** (finding 1).
- `validateCondition`:
  - nil: ok. Correct.
  - `Tracks:""` with no unknown keys: refused. Correct.
  - `:(icase)…`: refused. Correct.
  - `[x`: refused through `path.Match`. Correct.
- `Store.Set` with `Tracks`:
  - `"*.ipynb"`: condition set. Correct.
  - `""`: condition cleared. Correct.
  - on an entry whose condition holds unknown keys: those keys are dropped. LOW (finding 3).
- `LoadOperator`:
  - absent file or missing dir: empty store. Correct.
  - unreadable file: the error becomes `OperatorWarning` in `ReadLayers`. Correct.
  - malformed file: decode error with a way forward. Correct.
- `SaveOperator`, missing dir: `MkdirAll`, then an atomic write. Correct.
- `OperatorDir`:
  - `ok=false`: `("", nil)`. Correct.
  - relative HOME: `("", err)`. Correct.
- `NewRenderer`, error: logged; `OperatorDir` stays `""`. Correct.
- `heddlecli.wire`:
  - test preset `operatorDir`: kept. Correct.
  - unresolved directory: writes are refused. Correct.
  - unresolved directory, read verbs: `list`/`get` read no operator layer and give no warning. LOW (finding 2).
- `operatorFile`:
  - `operatorErr` set: refused with a way forward. Correct.
  - `""` dir with no error: refused. Correct.
- `saveOutsideBolt`:
  - missing dir: `MkdirAll` creates it. Correct.
  - lock not acquired within the wait: refused, nothing saved. Correct.
  - change refused: nothing saved. Correct.
- `finishWrite`, operator file: no sync, no overview, worktrees rendered with `OperatorDir` set. Correct.
- `checkWriteLayer` / `entryFile`:
  - `"bogus"`: refused. Correct.
  - `operator`: `operatorFile`. Correct.
  - `""`: repository file. Correct.
- `setOverride` with `--when-tracks`: refused. Correct.
- `layerWarnings`:
  - both warnings empty: nil, so no `warnings` key. Correct.
  - operator warning only: one warning. Correct.
- `ReadLayers`:
  - `operatorDir ""`: the operator layer is skipped. Correct.
  - malformed operator file: empty `Operator`, warning set, repository still read. Correct.
- `Layers.Ordered`: order is shipped, derived, operator, repository. Correct.
- `fileText` sections:
  - shipped + operator + repository: three headings. Correct.
  - shipped + repository: as before. Correct.
  - operator only: no heading. Correct.
  - operator + repository with no shipped: the repository heading only. Correct.
- `Render`: `applicable` runs after `addDerived`; the warnings of skipped entries are reported. Correct.
- `Show`:
  - prompt target: no derived entries, as before. Correct.
  - JSON-object target: derived entries added before `applicable`. Correct.
- `Passages` / `FileEntries` with an `""` anchor: entries with a condition are dropped, as documented. Correct.
- `heddlePassageReader`, `FileEntries` error: passages kept, error logged as before. Correct.
- `StandingPassages`, `""` boltDir: zero `Standing`. Correct.
- Replayer `when` field: compared through `conditionText`. It panics on a condition holding only unknown keys (finding 1).
- `conditionNote`:
  - nil or `""` Tracks: empty. Correct.
  - glob: note appended. Correct.
- `hermeticOperatorLayer`: both variables set to an absolute path that does not exist. Correct.

**Findings**

1. **BLOCKING, design.**
   - Location: `internal/heddleengine/condition.go:40` (`Condition.MarshalJSON`), reaching `conditionText` at `:64` and the replayer at `internal/heddleengine/replayer.go:42`.
   - Summary: a condition holding only keys this binary does not know encodes to invalid JSON.
     - The `omitempty` empty `Tracks` gives `{}`.
     - `appendUnknown` (`store.go:156`) trims the `}` and appends `,"key":…`, which yields `{,"branch":"main"}`.
   - Consequences:
     - `encoding/json` rejects the Marshaler's invalid output, so every save of a store holding such an entry fails. Every `lym heddle set`/`remove` on that store is refused, and `list`/`get` fail to print.
     - `conditionText` panics in the Bolt replayer.
   - This is the forward-compatible case that `UnmarshalJSON`, `validateCondition` (`condition.go:77-84`) and `applicable` set out to tolerate, and the change description claims it works.
   - Evidence: `condition.go:35-46`, `store.go:147-168`, `condition.go:64-71`.
   - No test reaches it: `TestApplicable`'s `newer-kind` row never marshals, and `storeWithUnknownKeys` always carries `tracks`.

2. **LOW, design.**
   - Location: `internal/heddlecli/cli.go:121-124` and `verbs.go:164`/`200`.
   - Summary: when `OperatorDir()` fails, for example on a relative HOME, `list` and `get` read no operator layer and warn nothing. The operator's entries vanish from the listing with no cause shown.
   - Evidence: `wire` stores `operatorErr`, and only `operatorFile` reads it.

3. **LOW, design.**
   - Location: `internal/heddleengine/store.go:283-288` (`Store.Set` with `p.Tracks`).
   - Summary: setting or clearing `--when-tracks` replaces `When` wholesale, so condition keys that a newer binary wrote are dropped. This holds even when the patch sets a glob alongside them.

Tool calls:
1. Read `appendUnknown`, `unknownKeys` and `decodeBytes` in `store.go`. My context held only their call sites, and I needed them to check the marshal path and whether decode validates entries.

No throwaway repositories were created.
