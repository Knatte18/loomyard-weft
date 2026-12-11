```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixer's changes agree with the sibling decisions, criteria and ledger rows they touch, and flag any twin text left unchanged.

1. **MEDIUM**, decision-record D1, "The doc also states", the closed-area bullet. This bullet was not changed and no longer agrees with the change set.
   - Unchanged text: "the block's `GIT_CONFIG_*` entries replace the area's inside a tent, which loses nothing there, since the `github` route injects the credential the area's helper would give."
   - The fix changed the `github` route to allow `info/refs` and `git-upload-pack` only, adding "It allows no `git-receive-pack`, so no push."
   - The area's helper credential presumably still pushes, so a tented process in a closed area now loses push. The "loses nothing" claim is stale.

2. **MEDIUM**, decision-record D7 against D8. The EXTERNAL extension was made in D8 but not in its D7 twin.
   - D8 now judges "A sender that signs as one of lym's programs, or that creel names EXTERNAL" by its peer process.
   - D7 counts only "a tented strand's" posts and program-signed posts from a tented peer. An EXTERNAL post from a tented peer to `<shortname>:SLACK` therefore stays uncounted.
   - The D7 acceptance bullet has the same gap: it names a program-signed row and no EXTERNAL row.

3. **LOW**, decision-record D1, setup steps. The token-scope step was not changed and no longer agrees with the route changes.
   - Unchanged text: "Make a fine-grained GitHub token limited to the hub's own repositories, contents, pull requests and issues."
   - The routes now allow reads alone ("It allows no write"), so the step should ask for read-only permissions. As written, it asks the operator for a write-capable token that no tented path uses.

4. **LOW**, support-log question ledger, Q5 and Q3. Both rows were not updated after D4 and D1 were rewritten.
   - Q5 still reads "Picked moving githubclient's credential directory and a read check at launch". D4 now moves only the token files, and the Slack lock, presence and peers files stay put.
   - Q3 still reads "`web_fetch` and MCP servers refused". D1 now also refuses URL-sourced image and document blocks.
   - Q4, Q8, Q12, Q13 and Q14 were revised; these two were not.

5. **LOW**, decision-record Scope In: "creel's daily byte budget on a tented strand's Slack posts, and its refusal of mail from a tented strand to an untented one."
   - D7 and D8 now also cover program-signed (and, in D8, EXTERNAL) senders whose peer is tented. The Scope bullet still names strands only.

6. **LOW**, support-log Turn 5 lens-review entries. These record history but now contradict the current record with no pointer to round 1.
   - "existing-paths 2, interactions 2, walkthrough 3, bound-breaker 7 (area token files): fixed, left to `areaengine`, out of D4."
   - "bound-breaker 1 … the receiver is judged by its last launch too."

Further tool calls: none. Everything checked was already in context.
Throwaway repositories created: none.
