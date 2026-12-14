---
round: 2
focus:
  - "Cards 3 and 4 (`_lym/plan/03-hubview-layouts-panels.md`, `_lym/plan/04-hubview-server.md`), the hubs panel's filter: follow one filter click through the link's hx attributes, the swap target, the pushed URL, the reload and the next five-second tile refresh. Does the filter named in D4 hold at every step, and does each card's test reach the attributes that decide it?"
  - "Card 3's `PanelRequest` and card 4's panel route `/h/<shortname>/p/<panel>?w=&h=`: can the panel build every URL it must render from what the request carries, and are the route's own parameters kept apart from the page's query?"
  - "Card 4's routes under `/h/<shortname>` (the page, `/l/<layout>`, `/s/<layout>.css`, `/p/<panel>`): what does each answer for an unknown shortname, a shortname two hubs share and a hub with a `Cause`, and does card 3's statement about a zero `ConfigDirs` hold for all of them?"
  - "Card 4's `Server.lastRequest` and card 5's idle check, `Run` steps and state file (`_lym/plan/05-hubview-lifecycle.md`): trace a first start, an idle exit and a re-exec against card 7's `open` readiness check. At each point, what do the state file, the listener and the last-request time hold, and is the kept Hubs list preserved?"
  - "Card 4's htmx 2.0.4 configuration and `view.js`: do the `responseHandling` order, a full-page answer swapped into the target a card names, and the request events `view.js` listens for (including what their detail carries) behave as the cards say? The vendored file is not in the repository until card 4 creates it, so settle each from the htmx 2.0.4 source if it can be read, and name any fact left unconfirmed."
---

The round 2 entries follow the areas where round 1 found gating defects or left htmx behaviour unconfirmed.
