```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F10 change set.

Findings whose set I left unchecked: none. F1 and F9 I checked with one search; the other sets (F2, F3, F4, F7) I checked against the report, index and description already in context.

1. **MEDIUM**
   - **Changed text:** `docs/research/peer-machines-live-trial.md`, fault 1 heading "**An approve that names no hub warns of nothing.**", and the `_lym/landing/summary.md` bullet "An approve that names no hub warns of nothing."
   - **Summary:** both state for every approve what holds only for the change of an already-approved peer.
   - **Evidence:** an approve of a pending offer without `--hubs` takes the offer's hubs (`docs/gate-farm.md:195`; `internal/peercli/approve.go:70-78`), and shows them in the prompt, or `Hubs: none` (`approve.go:168-169`). The report's preamble and `docs/research/README.md:298` say "hub-less re-approve", so the four places disagree.

2. **LOW**
   - **Changed text:** the preamble outcome "the silent hub-less re-approve" and the same phrase at `docs/research/README.md:298`, against fault 1 and step 2.
   - **Summary:** the outcome and index state "re-approve" as fact, but fault 1 never says it was one, and step 2 gives it only as "The reading that fits", with "Whether Septim's record already held `neve` then was not captured."
   - **Evidence:** those quotes. The hub-less approve on Septim is the one the fault records, and it is Septim's prior record that was not captured. Fault 1 saying it reads as a re-approve, with a pointer to step 2, would align the four places with finding 1.

Tool calls:
1. `git grep` over `docs`, `cmd`, `internal/peercli` and `lymnet` for the pairing-code, hub-less, WSL-only, fault-number, address and trial-name strings: my context showed no search for other sites. It found no other stale sibling. The address also sits in `lymnet/tailnet` test data, which the fix did not touch.

I created no throwaway repositories.
