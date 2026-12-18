verdict: fixed

## Parent changes

## Fixes

- f3ece702a — `TestPlanTable/lens_review` looked for the old one-sentence dispute evidence in the twill lead prompt; it now pins the two sentences the prompt renders, the shared dispositions fragment's evidence line and the plan's `A dispute's evidence is ...` line.
- 84ec88e22 — `TestRenderPrompts` looked for `Locate them with one ...` and `surgical Edits.`; it now pins `Locate the card's members with one ...` and `surgical edits.`, which the Webster body and the shared card rules fragment render.
