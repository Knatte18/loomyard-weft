```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fix carried out (F1–F6).

**LOW**: `internal/battenshed/land.go`, `landProducer.pull`. The merge wait's deadline also counts time spent waiting for the prime lock, so its stop can report a wait that never happened.
- **Where:** `deadline := p.deps.Now().Add(PrimeWaitBound)` is set before the first `acquirePrimeLock`, which can itself wait up to 10 minutes on a contended lock and still succeed.
- **Case:** a create or teardown holds the prime lock for close to 10 minutes, then the first pull meets a landing's merge record. `!p.deps.Now().Before(deadline)` is already true, so the row halts without waiting and says "the merge still stands after 10m0s", although it saw the merge once.
- **Rule it breaks:** `PrimeWaitBound` is documented in `primewaits.go` as the bound on "each single step". `TipLanded` starts its deadline only when its own wait begins.
- **Smallest change:** keep a zero `deadline` and set it at the first `ErrPrimeMerging`.

I found nothing else that breaks in the proposals as carried out.
- **F1:** I saw no lock in `internal/landingshed` or `internal/loomcli` that the wait, holding the land lock, would deadlock with.
- **F3:** none of the `Pull` callers I listed already holds the remote-refs lock, so the non-reentrant lock does not self-deadlock.

Tool calls:
1. One Bash call reading `pattern/PATTERN-fabric-core.md` and searching for the prime and land locks and the `Pull` callers, none of which was in my context.

I created no throwaway repositories.
