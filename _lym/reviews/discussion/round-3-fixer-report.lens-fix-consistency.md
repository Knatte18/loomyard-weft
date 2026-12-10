```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checking that the round-3 fix to D1 and D6 still agrees with the decisions, criteria and cross-references around it.

**[MEDIUM] D1's new remedy conflicts with D4 and D7**

The changed text is in D1: "a flow above 6 s alone for its template build shrinks its registration instead of splitting."

D4 says a queue flow "copies a registered run template that holds every run its steps land, one registration per flow start state, and adds no run through fabric while it runs." So a registration can shrink only if the flow drops the steps that land the runs it removes. There are two ways to do that, and neither is allowed:
- Drop the steps outright. D2 and D4's step lists and D4's accepted loss do not permit this.
- Move those steps to another flow over a second, smaller registration. That is splitting, which the sentence rules out ("instead of splitting").

D7 also says "the package keeps as few registrations as its flows' distinct start states need." That pulls against any remedy that adds registrations.

As written, the remedy leads to no step that D4 allows. The fix should say that the flow splits into flows over separate, smaller registrations, each holding only the runs its own steps land. D7 should note that this kind of split adds a registration.

**[LOW] D1's rationale omits pre-Parallel setup**

D1's rationale (decision-record.md:57-58) still gives the wall-time floor as "the summed time of its serial top-level tests plus its longest parallel test." The new D6 text says the other parallel tests' pre-Parallel setups run serially before release and fall in neither bound. The floor stays a valid lower bound, but the rationale does not show the extra serial cost that D6 now names. A reader comparing the two sees them differ.

No further tool calls made. No throwaway repositories created.
