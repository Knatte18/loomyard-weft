Task: check the docs-only fix (F2, F3) in docs/research/trial-step3-rerun-cs-sbone.md against the code facts I hold.

Finding 1, LOW. The text is the added line "The message goes on with a way forward that tells the operator to copy the shipped policy over the approved one and approve it again."
- The paraphrase matches `OutdatedAgentPolicyWayForward` (internal/tenting/tenting.go:679-685). That function returns "from a host shell, copy <agentPolicyFile> of the loomyard repository, at the commit the running lym was built from, to <target>, then approve it with <ApproveLine>". It says to copy the policy to the hub's grants file and approve it, and the paraphrase says the same.
- The paraphrase is looser than the code in one place. The code says to copy the policy from the repository at the commit the running lym was built from. It does not say to copy "the shipped policy over the approved one".
- The note says the message is wrong because the approved policy already is the shipped one. The way forward therefore advises a copy that changes nothing. That fits the note's argument.
- This is not an error, and I'd leave it as it is.

Finding 2, LOW. The text is the quote ending "grants no such write; way forward: …".
- The format string at internal/shuttleengine/tenter.go:228 continues with `; way forward: %s` immediately after "grants no such write". The quote's ellipsis is therefore placed correctly.
- I could not check the earlier part of the quote against the code. In the string, `%s` stands for the joined path, the program name and the `stopped` text. The quote shows the expanded forms, and I have no pane output to compare them with.
- The review already flagged the printed text as unverified. This is not a new problem.

Line-break edits (F3): both breaks now fall at a comma before a clause. The lines are under 120 characters, except the new paraphrase line. That line is a single sentence of about 130 characters, which is over the limit.

Finding 3, NIT. The changed text is the added paraphrase line, "The message goes on with a way forward that tells the operator to copy the shipped policy over the approved one and approve it again."
- It runs over 120 characters, so it breaks the semantic-line-break limit that F3 itself enforces.
- A fix is to break it at "and approve it again", or to shorten it.

Calls made: none. My context already held the edited file, tenter.go:215-239 and the `OutdatedAgentPolicyWayForward` function.

I created no throwaway repositories.
