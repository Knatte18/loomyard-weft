# State the threat model on one page

Adds `docs/security.md`, a short page on what lym defends against, what it does not, and which risks are accepted.
It links to the rules and code behind each defence instead of restating the rules.

- **Defences** cover mistakes by lym's own agents, text from strangers, and machines that are not approved peers.
- **Not defended:** an agent that works against the user, another process of the same user,
  a hostile dependency and a compromised provider.
  The shell guards are described as guardrails and not a barrier.
- **Accepted risks** holds only what has a recorded decision, with its source:
  agents and what they build run with the user's own rights, for now.
- **Open risks** holds every other risk found.
  None of them is recorded as accepted, so each still needs a decision to accept or refuse it.

The `PATTERN-network-module` line in `PATTERN.md` now links to the page.
`docs/research/cherny-workflow-study.md` is marked acted on, and its outcome and the index line in `docs/research/README.md`
say which of its proposals were taken over.

The change is documentation only.

## Check by hand

No test checks the page's claims, so these are for a reader to confirm in `docs/security.md`:

- The config-write defence is not overstated (last bullet under "Mistakes by its own agents"),
  measured against Guards in `internal/configcli/doc.go`.
- "Open risks" leaves out no limit recorded in the documents the page links to.
- Each entry under "What it does not defend against" is covered under "Accepted risks" or "Open risks".

## Merge danger

**Door:** two-way
**Blast radius:** docs
