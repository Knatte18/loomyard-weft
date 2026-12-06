```yaml
lens: fix-proposal
outcome: reported
```

The fix-proposal lens found three cases where a proposal the fixer carried out breaks down.

**1. MEDIUM — D3's new question-routing text, the F1 and F2 proposals together.** A question the module has marked taken can hold its asker's turn end forever when the module dies or hangs.
- The fixed D3 says creel counts a module-held question as open, and that the module marks a question taken once it hands it to an answerer.
- `isChaseable` stays strand-only, so nothing chases the original.
- Creel's new sweep moves only untaken posts, so the taken question is never moved.
- The answerer's deadline is enforced by the module, which is dead. The knock-off runs in the same dobby, so it is dead too.
- In this state `AwaitsReply` stays true and the asker's turn end is held with no bound.
- Evidence: `isChaseable` in `internal/creelengine/chase.go` needs a strand holder. The sweep settles a question as holder-gone only through `chaseableLocked` (`internal/creelengine/sweep.go:267-268`), so a question a program holds is never settled that way.
- What would close it: the fallback move should also cover a taken question the asker still waits on once the tick record is stale. Or creel should settle it as unanswered after `StaleAfter`.

**2. MEDIUM — D4's F7 rule against D3's F1 text.** The F7 sentence drops the reply when the run is no longer under this dobby, and contradicts the F1 settle rule.
- D3 now says the original settles only when the module relays a reply or the asker is removed.
- Take a run moved to another machine whose asker is still alive. The orch's answer is dropped, and the original stays open with no reply on its way.
- The asker's turn end stays held until the knock-off fires, and the knock-off belongs to a dobby that no longer drives the run.
- Evidence: the fixed D3 says "The original settles only when the module relays a reply to it or its asker is removed." D4 now says it "drops the reply … when … its run is no longer under this dobby."
- What would close it: settle the original as unanswered when the module drops the reply.

**3. LOW — D4's F8 sentence, the forward carrying the original's topic.** A question's forward can be superseded while it is unread, and then nothing on the orch side remains.
- Supersede returns every unread message from the same sender to the same holder under that topic, and answers its wait as returned (`internal/creelengine/verbs.go:268-280`).
- The sender is now the module, so a newer notice of the same topic returns an unread question forward.
- The original stays open with no forward and no chase, and only the knock-off would ever reach it.
- What would close it: forwards of `--expect-reply` questions should not carry a topic.

F5, F6, F13, F14, F16 and F17: no case found that breaks them.

I created no throwaway repository.

Tool calls beyond my context:
- I grepped `internal/creelengine/sweep.go` for the holder-gone and asker-gone settle paths. My context showed `sweepSubjects` but not the loop that settles questions, which I needed to check whether a question a program holds is ever settled as holder-gone.
