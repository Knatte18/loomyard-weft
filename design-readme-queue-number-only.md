# README Queue cell repeats After for a waiting task; it should hold only a start number

`readme-queue-number-only` · Note · bug, board

## Seen

The README's task tables, from `board-readme-views`, have both an After column and a Queue column.
For a task waiting on open dependencies, Queue reads `after T18, T22`, the same entries After already lists (operator, 2026-11-30).

## Operator decision (2026-11-30)

A queue position is a number. The Queue cell holds the task's start number and nothing else.

## Idea

- A released task the dobby would start next gets its number in start order.
- A task waiting on dependencies, or held, gets an empty Queue cell; After already says what it waits for.
