```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked that each refusal, next step, row and test the fix introduced can be reached from the state it names and makes progress. I found four problems.

1. **MEDIUM. D15's dev mode refuses the POST that D3's `open` uses to hand over its path.**
   - Changed text: D15 says "A server in dev mode therefore refuses every POST", and "`lym view open --dev <dir>` … ends that server and starts one in dev mode on that directory".
   - Evidence: D3 says "`lym view open` hands its hub's path with a POST to the server's `/hubs` route".
   - Effect: after `open --dev` starts the dev server, its own path hand-off is refused. A hub that is reached only through `open` can't be served in dev mode, and the D15 way forward ends at a server that won't take the path.
   - Fix: exempt `/hubs` from the dev-mode POST refusal, or hand the path some other way.

2. **MEDIUM. A handed path with a duplicate shortname is dropped with no refusal, and `open` then lands on the other hub.**
   - Changed text: D3 says a handed path passes only when "its Bolt record reads a shortname no recorded hub holds; a path that fails is dropped". The D3 criterion says "a handed path whose shortname a recorded hub holds is dropped".
   - Evidence: D4's new refusal covers only "Two live hubs that read one shortname", meaning recorded ones. Under D4, `open` lands "on its own hub through `/auth`", but `/h/<shortname>` resolves to the recorded hub that holds that shortname.
   - Effect: the operator who runs `lym view open` in the unrecorded clone silently gets the other hub's pages. They get no refusal and no way forward, such as the "remove the extra clone" text that `hubregistry`'s `Lookup` gives.
   - Fix: `open` should refuse, or `/auth` should answer D4's refusal naming both paths.

3. **LOW. Ending a server for a dev switch has no hold for a child verb in flight.**
   - Changed text: D15 says "ends that server and starts one in dev mode", and "`lym view open` without `--dev` against a dev-mode server ends it".
   - Evidence: D1 holds the re-exec "while any D9 child verb runs", and the idle exit "waits" for a running child within D9's bound. D15's end has neither.
   - Effect: a child's refusal display is lost exactly as F3 described for re-exec.

4. **LOW. D9's "the server removes the record once the child ends" names a step with no exported API behind it.**
   - Changed text: D9 says "registers with `runproc.ChildRecord` … the server removes the record once the child ends".
   - Evidence: the exported record functions in `internal/runproc/record.go` are `RegisterOrch`, `IsRegistered` and `Register` (lines 128, 133 and 148). No exported remove or unregister function was found.
   - Fix: name the removal path, either a new runproc function or runproc's own dead-pid pruning.

I checked the remaining introduced ways forward and they hold: D4's refusal text from `Lookup`, D1's lock-window exit with the `lym view open` mark, the 422 and 409 swaps, the D8 per-machine throttle argument (`[<farm-machine>]`, `MaximumNArgs(1)`) and the older-ticket pid fallback.

Tool calls beyond context:
- `internal/configengine/layers.go:395-430` and a grep of runproc exported functions: needed the guard-key layer refusal and whether a runproc record-removal API exists, which my context didn't show.
- A grep of `internal/configcli` for the default `--layer`: needed to know which layer `lym config gate --set farm.enabled` writes from the prime. The default is the module's own file, so it raises no finding.

I created no throwaway repository.
