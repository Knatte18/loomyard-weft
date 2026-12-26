# Accept or refuse each open risk in the threat model

`accept-open-security-risks` · Note · user, docs · done

The threat model, `docs/security.md`, lists the risks below as open: no doc, commit or board entry records that you accept them.
Answer each with accept or refuse. Your word to the orch is enough.

1. **Unmarked text.** Web pages, dependencies and command output reach an agent with no mark, and the pull request review session may act on any comment on the pull request.
2. **Edits after vetting.** A vetted issue is bound to its number of comments, so an edit of its text after the vetting goes unseen.
3. **Secrets by name only.** The secret check reads file names, never content, so a secret in a file of any other name is pushed. A raw `git push` passes no secret check at all, and the orch's session, like that of a `lym shuttle run` that an orch or you start, is exempt from the guard that refuses it.
4. **Landing with no human reader.** With `beam.pull_request` set to `off`, no person reads a change before it reaches the main branch: agents' reviews and the tests decide, and only a change to a file that an editor or direnv runs on its own waits for your approval. With `landing.deploy` a landed change also becomes the next lym.
5. **Credentials an agent can read.** The GitHub and Slack tokens and the release key lie unencrypted in your files, and the release key can sign a lym that linked machines install.
6. **Acting as the operator.** A process of your user can use the hub view's token, or claim to be one of lym's programs in creel. Off Linux, creel takes a sender's identity from the environment alone.
7. **Action scripts.** Without `operator_release`, an orch can release a script that runs with your rights, even when agents change the code it calls.
8. **Peers behind a Windows port proxy.** In WSL without its own Tailscale, lym cannot tell who connects; an unknown caller gets no link, but can leave key files without limit.
9. **The word of a relay.** Two machines linked through a relay trust it for who the other one is.
10. **Readable files on an own-user farm.** A peer's run can read files outside your home that every user may read, and the mode confines the runs, not the server.
11. **Announcements on a local network.** They show that a machine runs lym, and a forged one can hide a machine from a join by name.
12. **The orch's config writes.** The hub's orch can widen which hubs are trusted and change the commands lym runs, such as with `creel.trusted_hubs`, `landing.deploy` and the gate's commands.
13. **A hostile dependency.** On your own machine a build or test runs it with your rights.
14. **Trusted providers.** GitHub, Slack, Tailscale and the model's provider are trusted.
15. **Script in a dev-mode hub view.** A script an agent writes into the view's directory can read every panel and carry it off.

## What the orch does with the answer

- An accepted risk moves to Accepted risks in `docs/security.md`, with this note and the date as its source.
- A refused risk becomes a note of its own about what would close it, and stays open on the page until that lands.
