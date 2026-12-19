---
verdict: CONTINUE
rationale: "F1 cites a breach of the same-bytes condition in PATTERN-gitrepo-client-boundary, so it is gating and I relabel it from LOW to BLOCKING; no other finding (F2 to F5) is gating."
---

**F1 (departed: severity LOW to BLOCKING).** The review entry says the in-process ref write accepts an upper-case sha and writes it as given, where `git update-ref` writes lower case. It states this goes against the condition the pattern entry states. The `PATTERN.md` index line for `PATTERN-gitrepo-client-boundary` does allow an in-process git-dir write only where git writes the same bytes.

The prompt's Constraints make a finding that cites an entry violation gating and bar rating it below BLOCKING. The entry therefore wins over the reviewer's LOW label and over the facts table's gating count of 0. The review also says the push paths always pass lower case, so the exposure is a caller-supplied sha.

**F2 to F5** keep their labels. F2 and F5 concern the wording of the pattern background file and cite no broken rule. F3 is a question for the run's parent. F4 is a `design` finding at NIT.

The review has no `## Focus departures` section, so there is nothing to ratify.
