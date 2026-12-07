---
round: 1
focus:
  - "internal/autonomyengine/release.go offerDrafts, with relay.go and the dispatch and forward-settling path: is a slug recorded as offered only when the offer reached the orch? Check a forward creel gives up on, a replaced or restarted orch strand, a held or answerer path, and a failed record write."
  - "internal/autonomyengine/release.go offerFingerprint and the pruning of `Offered`: does a draft the orch left come again exactly when its entry changes? Check writes that are no entry change, an entry that stops qualifying and returns (level read failing, park, project member), and a change to what holds it from outside the fingerprinted entries."
  - "The level read for a project offer: planOffers asks each member task's level, while the dispatched item carries the project slug. Can the verdict, instruction stencil or recipient of the item then differ from what qualified it?"
  - "How a draft-offer item picks its instruction at each level, including a level that drops between the plan and the take: does it always get autonomy-kind-draft-offer, or the intended fallback?"
  - "contracts/stencils/autonomy/autonomy-kind-draft-offer.md: check its commands against the real `lym board` CLI (set-deps replacing or adding to depends_on, set-status releasing a project with its members, how a why is passed), and its depends_on rule against drafts offered together that share a module label."
  - "Search the whole repository for text that still says lym or the module releases a draft task, or sets its depends_on, beyond the files the diff changes (orchrole files, stencils, docs, specs, doc comments, the module-down fallback)."
  - "_lym/landing/summary.md `## Merge danger`: check the two-way door and the blast radius against the changed settlement row and the new relay-record field."
---
