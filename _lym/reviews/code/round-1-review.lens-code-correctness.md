```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Cases run**
- `Resume` with `deps.PullBolt == nil` (test env, hub-wide): the pull is skipped and the in-lock read decides. Correct.
- `Resume`, `PullBolt` fails with an error other than an unreachable origin: it returns the wrapped error with a way forward, before `Clear` and before any lift. Correct.
- `Resume`, slug, `pauserecord.Read` fails in the pre-check: the error is returned unwrapped and nothing is cleared. Before the diff this read ran only while a hold stood. Now it runs on every slug resume, but a broken record would fail the later `Update` anyway. Correct.
- `Resume`, slug, hold standing and own entry bolt-hold at the pre-check: refused before `Clear`, so nothing is cleared. Correct, and it matches the doc.
- `Resume`, slug, hold not standing at the pre-check and standing under the lock, own entry bolt-hold (the race row): `Clear` runs, then `pick` refuses and `Update` writes nothing. The entry stays live, but the pause intent is already cleared and pushed. Wrong against the doc (finding 1). In practice the state is safe: the dobby keeps the bolt-hold entry while the hold stands and drops it afterwards. A retry meets the verdict's held refusal. So the cleared intent only drops a pause the operator asked to end.
- `Resume`, slug, own entry EXTERNAL, adopt lands between the pre-check and the lock: `SyncBoltHold` skips a slug that has its own non-bolt-hold entry (bolthold.go, the `hasOwn` continue). In-lock, `readResumeHold` returns standing. The target is lifted and replaced by a bolt-hold entry. Correct.
- `Resume`, hub-wide (`slug == ""`), hold lands before the lock (the race row): `readResumeHold` returns standing. The bolt-hold entries are kept, the hub entry is lifted, and no pair is pushed. Correct.
- `Resume`, hub-wide, hold clears between the dobby writing an entry and the in-lock read: the in-lock read sees no hold, so the stale bolt-hold entry is lifted with no replacement. That is correct now that the hold is gone.
- `readResumeHold`, `BoltHold` errors: the error is wrapped with a way forward. Inside the lock it surfaces through `Update`, so nothing is written. Correct.
- `readResumeHold`, `slug == ""` while a hold stands: returns the hold and never refuses. Correct.
- `readResumeHold`, hold standing, slug with no own entry: returns the hold. The existing covered refusal in `pick` still fires. Correct.
- `pullBolt`, no Bolt dir: nil. Origin unreachable: nil. Any other pull error: wrapped. Correct.
- `boltHoldState`, no Bolt dir: zero state. A `ReadOwners` error is returned. With no holds: zero. With a fix task the other holds don't hold: `FixTask` is set. Unchanged logic, correct.
- `HubDeps`: it is the only builder that sets `BoltHold`, and it also sets `PullBolt`. Correct.

**Findings**

1. **LOW · consistency** · `internal/tenderengine/resume.go:126` (with `doc.go:57-60`)
   - The doc says `Resume` "refuses a slug whose own entry is a bolt-hold one, with nothing lifted or cleared".
   - The refusal can now come from the in-lock `readResumeHold` call (resume.go:165), which runs after `req.Clear` (resume.go:158-162). So in the race window the run's pause intent has already been cleared and pushed when the refusal returns (runintents.go `Clear`, which calls `commitRunIntent`).
   - The doc states a guarantee the code no longer holds. The state left behind is benign, as the case list above shows.

2. **LOW · consistency** · `internal/tenderengine/resume.go:165-167`
   - The in-lock bolt-hold refusal reaches the caller wrapped as `update pause record &lt;path&gt;: tender: p1 is held by an adopt…`. `pauserecord.Update` (record.go:136) adds the prefix; `state.UpdateJSON` (state.go:174-175) passes the error through unwrapped.
   - The same refusal from the pre-check opens with `tender: p1 is held…`, so one refusal reads two ways depending on timing. The way forward is still present.
   - The existing in-lock "has no pause of its own" refusal has the same shape, so this follows existing practice.

**Tool calls**
- Read `state.UpdateJSON` (state.go:157-179): my context showed only `pauserecord.Update`'s wrap, not whether the lock layer also wraps the `mutate` error.
- Read `tendercli/cli.go:300-350`: to see how the CLI caller handles a refusal after `Clear` has run; my context had only the grep hit.

I created no throwaway repositories.
