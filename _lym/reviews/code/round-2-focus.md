---
round: 2
focus:
  - "internal/discussionparser/append.go insertDecision: does a multi-line Decision or Rationale whose first or any unfenced line is an ATX heading get refused before anything is written, with the record left unchanged, and does a heading inside a fence still pass?"
  - "internal/loomcli/decision.go refusal switch for lym loom decision add: does an open-fence or heading refusal from discussionparser reach a way-forward clause that names closing the fence or removing the heading, rather than only re-running the verb, per PATTERN-refusal-way-forward?"
  - "internal/discussionparser/append.go: is a multi-line text written with its first-line indent kept, so a text opening with an indented code block stays a code block, while the empty checks still trim; and do the doc comments in append.go and doc.go claim only what the code does?"
  - "internal/discussionparser/append.go: is a one-line Decision or Rationale starting with a fence run such as ```text accepted, since it is written on its label's line, while a multi-line text that leaves a fence open is still refused?"
---

Each entry checks a change the latest commit of the range, fb3b90d72, makes to the refusal and layout rules of `lym loom decision add`.
