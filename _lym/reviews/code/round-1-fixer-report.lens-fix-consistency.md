Findings (fix-consistency lens; scope: stale twins of the changed text):

1. LOW — `internal/gatecli/doc.go:~464`, "A run that already waits keeps the farm's last weighing while the farm is so."
   - F9 narrowed this to a wait on the farm; a wait on this machine now stays local, as the `placeTier` doc now says. The package doc still reads as general.
   - F7 also adds a retry path that the same paragraph lacks. The paragraph says a request is retried when it "fails while it is so", but `placeTier` now also retries when the farm holds a newer connection than the request was made on.

2. LOW — `internal/gateslot/doc.go:149`, "A `gate.tier_parallel` entry for a tier the config does not declare is dropped with a logged warning."
   - F10 adds the same drop and warning for `gate.farm.tier_parallel`. The sibling sentence in the package doc names only `gate.tier_parallel`. Line 112 of the same file describes the farm key without it.

3. LOW — `_lym/landing/summary.md`, "What changes" and "Design decisions".
   - Design decisions: "A failed farm request is retried only when the listener reports the farm as redialing at that moment." F7 falsifies this, because a request is now also retried when the farm already holds a newer connection.
   - "What changes", redial bullets: "A run that already waits keeps the farm's last weighing during a redial instead of moving its wait to this machine" is now true only for a wait on the farm (F9).
   - "What changes", redial bullets: the retry sentence omits the newer-connection case (F7).
   - "What changes", redial bullets: the redial wait is now bounded by a monotonic deadline (F8), which the summary does not say.
   - "What changes", config bullet: it does not mention F10's dropped-with-warning entries for an undeclared tier.
   - Tests section: the `TestLoadConfig` row list omits the undeclared-tier row.

4. LOW — `_lym/landing/summary.md`, F3 dial timeout.
   - The summary says nothing of the change to the farm's candidate dial timeout, which is now 15 s instead of the silence bound. The review noted that no description named it.
   - This is a reader-visible gap, though the finding only asked for the code and package doc, which are done.

No stale twin found in `serve.go`, `farmroute.go`, the configreg test, `template.yaml` or the `TestLoadConfig` rows. The two call sites of `undeclaredTierParallelWayForward` now pass the key.

Calls made:
1. `grep` over docs, package docs and templates for redial and undeclared-tier wording: to find twins of the changed text that my context lacked.
2. `sed` of `internal/gateslot/doc.go` lines 146–153 and `internal/gatecli/doc.go` lines 456–470: to read the exact sibling sentences the grep located.

No throwaway repositories created.
