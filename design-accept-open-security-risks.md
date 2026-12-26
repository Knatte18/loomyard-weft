# Accept or refuse each open risk in the threat model

`accept-open-security-risks` · Note · user, docs

The threat model, `docs/security.md`, lists the risks below as open: no doc, commit or board entry records that you accept them.
Answer each with accept or refuse. Your word to the orch is enough.

1. **Unmarked text.** Web pages, dependencies and command output reach an agent with no mark, and the pull request review session may act on any comment on the pull request.
2. **Edits after vetting.** A vetted issue is bound to its number of comments, so an edit of its text after the vetting goes unseen.
3. **Secrets by name only.** The secret check reads file names, never content, so a secret in a file of any other name is pushed.
4. **Landing with no human reader.** With `beam.pull_request` set to `off`, only agents' reviews and the tests stand between a change and the main branch, and with `landing.deploy` also the next lym.
5. **Credentials an agent can read.** The GitHub and Slack tokens and the release key lie unencrypted in your files, and the release key can sign a lym that linked machines install.
6. **Acting as the operator.** A process of your user can use the hub view's token, or claim to be one of lym's programs in creel.
7. **Action scripts.** Without `operator_release`, an orch can release a script that runs with your rights, even when agents change the code it calls.
8. **Peers behind a Windows port proxy.** In WSL without its own Tailscale, lym cannot tell who connects; an unknown caller gets no link, but can leave key files without limit.
9. **The word of a relay.** Two machines linked through a relay trust it for who the other one is.
10. **Readable files on an own-user farm.** A peer's run can read files outside your home that every user may read.
11. **Announcements on a local network.** They show that a machine runs lym, and a forged one can hide a machine from a join by name.

## What the orch does with the answer

- An accepted risk moves to Accepted risks in `docs/security.md`, with this note and the date as its source.
- A refused risk becomes a note of its own about what would close it, and stays open on the page until that lands.
