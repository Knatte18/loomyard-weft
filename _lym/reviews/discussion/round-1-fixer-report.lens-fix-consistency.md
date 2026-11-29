```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changes agree with the sibling decisions, criteria and cross-references they touch, and find any twin text left unchanged.

1. MEDIUM — D7, "Once it has no active run, the server writes the binary…" together with "the server holds that caller's new requests ungranted". The starvation the F10 premise describes is still there. Only the mismatched caller's grants are held, so the other caller, whose build matches the server's, keeps getting grants. Under its steady load the server may never reach "no active run", and the pending update can wait forever. Evidence: D7 holds grants for "that caller's new requests" only, and the swap waits on the server having "no active run" at all. Nothing in the record bounds that wait. D7's Bound covers only "at most once per 10 minutes".

2. LOW — D13 Bound, "the farm's queue report carries the hold; a held call moves local under D15 once the local finish is earlier". Two things are stale:
   - D15 was left as it was. It still describes the farm queue report as giving only "each holder's start and the expected run time its caller sent", without the hold.
   - D15 moves a call only when the other finish is "earlier by at least 10 %", but D13 says "once the local finish is earlier".

3. LOW — D11 says the install directory "holds only the server binary, the previous binary, the lock, the handoff socket and the pairings file". D2 has the snippet write each fetched answer "to a temporary name in the install directory". The word "only" contradicts that sibling.

4. LOW — The Constraints line lists the paths named only in `internal/lymdirs`: RAM root, install directory, Go directory, token file and listener socket. It leaves out D2's new store, the hub's farm directory that keeps `lymfarm` copies by SHA-256.

5. LOW — Several lines in `support-log.md` now disagree with the changed decisions, and only the F30 line was updated:
   - Turn 5: "Local 'waiters ahead' undefined … fixed in D15, Wait records locally". D15 now reads the priority tickets.
   - Turn 5: "Ambient capability step unstated … fixed in D11". D11 now uses no ambient capability.
   - Turn 5: "Two hubs on one port … fixed in D4, the bind failure is shown in status". D6 now picks a free port by binding port 0.
   - Question ledger: "a loopback-only user and network namespace per run". D11 now uses no user namespace in production.

No further tool calls made.
