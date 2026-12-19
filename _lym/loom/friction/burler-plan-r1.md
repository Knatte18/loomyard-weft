# Fixing plan review round 1: `lym loom remove-card` and ranged card references

`remove-card` rewrites only the first number of a range written `cards N to M`, or of a long comma list mixed with a range.
Removing card 3 turned `cards 4 to 8` into `cards 3 to 8` (correct is 3 to 7), turned `cards 21 to 23` into `cards 20 to 23`, and left the tail of `cards 1, 4 to 9, 12, 13, 18, 20, 25 and 26` unrewritten.
It reported no `prose_mentions` for any of them, and `validate-plan` passes with the wrong numbers, so they were found only by grepping every card reference afterwards.
