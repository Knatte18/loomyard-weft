## Goal

```markdown
## Seen

The agent policy grants a tent write access to the records store's git directories (bolt-git-objects, bolt-git-refs, bolt-git-logs) so tented `lym` verbs can commit and pull there.

## Idea

Once every records write goes through creel's broker, drop the three grants from the agent policy and from tenter's test data, and add the three directories to the tent check's write probes.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): tenter's copy of the agent policy changes in tenter, then go.mod bumps

Decision: The orch asked ten:orch (creel #8312) to drop the three Bolt git grants from tenter's cli/testdata/lym-agent/grants.yaml and tag a release. The run edits nothing in the tenter repository; once the orch mails the version, the run bumps tenter in go.mod and go.sum to it, and the parity test passes as it stands.

Rationale: tenter's repository belongs to its own hub; the parity test is right to fail until both copies match.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
