```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through a concrete case, including the failure of each call it makes.

**List: function or branch, the case I ran, correct or not**

- **`rootDrive`, target `root` or the prime's name:** `resolveBeamTarget` returns the prime target with an empty slug, so the verb refuses the prime. Correct.
- **`rootDrive`, `resolveBeamTarget` fails (a task pair, or a slug with no local pair):** it returns a nil result, so the output is a plain error envelope. Correct.
- **`rootDrive`, `BeamDown` fails after the strand is removed but `endLiveDobby` fails:** the report is kept and the error is returned. The beam is still self-driven with its orch down, and the refusal names `lym beam start`. Correct.
- **`rootDrive`, the caller runs inside the target beam's own orch pane** (for example `! lym beam root-drive b` typed in b's orch session): `stopOrch` removes the strand, which kills the caller's own process tree, as the `BeamDown` doc says at `internal/orchcli/stop.go:44`. The dobby end, the orch process end and the owner write never run, and nothing is reported. The beam is left self-driven with its dobby live and its orch gone. **Not correct (F1).**
- **`rootDrive`, `EnsureIdentity` fails** (no lym config directory resolves): this happens after `BeamDown`, so the beam is already down. The message only says to fix the cause and run again; it does not name `lym beam start &lt;slug&gt;` as the way back. The failure is detectable before anything stops: `boardengine.IdentityRefusal` exists for that and is pure. **Not correct (F2).**
- **`rootDrive`, `SetOwners` returns an error (push or pull failure):** the beam is down and still self-driven, and the error tells you to rerun. Consistent.
- **`rootDrive`, `write.Lost[slug]` set because the prime was taken over meanwhile:** the write stood, the beam is root-driven under the other machine, and the message names `lym adopt`. Acceptable.
- **`rootDrive`, the entry was marked done or root-driven between the judge and the write:** the plan skips it without recording a loss, so the verb reports `RootDriven` true. For root-driven that is the true outcome. For done it is a harmless edge. Correct enough.
- **`judgeRootDrive`, the slug is not on the board:** the zero `Entries` value fails `IsProject`, giving the "no open beam" refusal. Correct.
- **`judgeRootDrive`, the slug is already root-driven:** refused, naming the driver (`root` in the test). Correct.
- **`judgeRootDrive`, the beam's recorded owner is another machine, or a former name of this one:** `OwnedElsewhere` reads the name through the registry, so another machine is refused and a former name of this machine is let through. Correct.
- **`judgeRootDrive`, parent `""` with the prime owned elsewhere:** refused, naming `lym adopt root`. Correct.
- **`judgeRootDrive`, nested beam whose parent `p` is self-driven and owned here:** `Effective(p)` reads here, so the beam passes and the driver is `p`. Correct.
- **`planOwnerWrite` RootDrive case, a named non-beam (`grouping`) or a task:** `continue`, left alone. Correct.
- **`planOwnerWrite` RootDrive case, a beam owned elsewhere:** recorded as lost before the switch. Correct.
- **`planOwnerWrite` RootDrive case, a self-driven beam owned here:** owner cleared and the mark set. Correct.
- **`settleOwnerWrite` for a root-drive write:** the entry now reads root-driven, so the settle judges its effective owner (the owner of the worktree above). The test row with the prime owned elsewhere reads as lost, as intended. Correct.
- **`SetOwners` validation, RootDrive together with Prime, Claim, Takeover, Replace or Beam:** refused. Correct.
- **`ownerWriteMessage` for a root-drive write:** names every requested slug, including any left alone. That is cosmetic. Correct.
- **`stopOrch`, `Strands()` returns `ErrNoSession`:** `strands` is nil, `trackedStrand` returns false, and the result is removed false with no error. The stop is still recorded as interrupted. Correct. `reedStrandOps.Strands` passes the status error through unchanged, so the wrapped sentinel survives.

**Findings**

1. **F1. Severity: MEDIUM. Class: design. Location: `internal/beamcli/rootdrive.go:192` (`rootDrive`, the `orchcli.BeamDown` call).**
   Summary: run from inside the target beam's own orch pane, the verb kills itself when it removes the orch strand. The beam is left self-driven with its dobby live and no orch, the owner write is never made, and nothing is reported.
   Evidence: `internal/orchcli/stop.go:44` ("The strand's removal ends the orch's pane and every process below it, so a caller inside that pane ends there"). The verb's own Long text says it runs "from any beam". `orchcli` already has `callerInPane` (`internal/orchcli/cli.go:178`, used in `moveaccount.go:188`), and the hub stop runs detached (`internal/beamcli/hubstop.go:75`) for this reason.
   Fix: before anything stops, refuse a caller inside the target's orch pane, naming a shell outside it as the way forward, or run the stop and the write from a detached process.
2. **F2. Severity: LOW. Class: design. Location: `internal/beamcli/rootdrive.go:196-199`.**
   Summary: the identity needed for the write is ensured only after `BeamDown`. A machine whose config directory does not resolve gets the beam taken down and then refused, and the refusal omits `lym beam start &lt;slug&gt;` as the way back.
   Evidence: `internal/beamcli/rootdrive.go:196-199`. `internal/boardengine/identity.go`: `IdentityRefusal` "reads no file and writes none" and exists to check this ahead of time.
   Fix: call `boardengine.IdentityRefusal()` in `judgeRootDrive`, before the stop, or add the `lym beam start &lt;slug&gt;` way back to this refusal.

**Tool calls**

- Read `settleOwnerWrite` and `reedStrandOps.Strands`: the context did not hold how a root-drive write is settled, or whether `Strands` keeps `ErrNoSession` wrapped.
- Grepped `callerInPane` and the detached-stop handling, and read `ReadIdentity` and `EnsureIdentity`: the context did not hold how `orchcli` treats a caller inside the pane, or whether the identity can be checked before the stop.

I created no throwaway repository.
