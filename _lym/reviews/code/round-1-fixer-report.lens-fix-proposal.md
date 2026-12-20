```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the F1 and F4 changes the fixer carried out as proposed.

1. **LOW**: `Renderer.read` doc in `internal/heddleengine/render.go`: "a file still absent or blank after the whole wait is a lasting state, so that read is kept". The proposal's premise does not hold as stated, because the code takes one sample after the wait and never establishes that the file stayed absent or blank.
   - Concrete case: a writer holds the lock past the wait. The first read is not whole for some unrelated reason, such as `lym_override` on with no override file. The second read lands while a Bolt replay or checkout has `heddle.json` momentarily absent.
   - `ReadLayers` then returns an empty repository layer with a nil error. `Render` rewrites the target files without the repository section, and `Passages` returns no repository passages. Before the change, the render refused and wrote nothing.
   - The window is very small, and it is related to F2, which is with the parent.
   - Evidence: the new branch `if layers, err := ReadLayers(boltDir); err == nil { return layers, nil }`, and `loadFile` returning an empty store with nil error on `os.ErrNotExist`.

2. **LOW**: the refusal kept in the same branch: "the Bolt checkout stayed locked for %s, so %s was not read". It is now returned only after the file has been read and that read failed, and the read's error is thrown away.
   - Concrete case: `heddle.json` is undecodable (or `heddle.yaml` is invalid) while the lock is held. The user is told the file was not read and to run render again.
   - The decode error and its `git checkout HEAD -- heddle.json` way forward only appear once the lock is free.
   - The proposal said to keep the existing refusal, but its "was not read" clause no longer matches what the code does.

F4: nothing found in the proposal. The override assertion covers a wrong AND on `overridesWhole`. Dropping the term altogether is still unobserved with a whole override file, but the finding's `fix` did not ask for more.

No throwaway repositories created.

Tool calls:
- `grep` for `BoltLockWait|stayed locked` in `*_test.go` under `internal` and `cmd`: my context had only searched non-test files. No other test relies on the old refusal; `cmd/lym/passagereader_test.go` only builds its own error.
