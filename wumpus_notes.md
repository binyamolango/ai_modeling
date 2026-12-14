# Wumpus Knowledge Base TODOs

## Basic concept

Think of each variable as a numbered yes/no question about one cell. The number
identifies the question; the solver figures out whether its answer is yes or no.

```text
              THE QUESTION
       "Is there a Wumpus at (0, 1)?"
                     │
          mapping assigns number 7
                     ▼
             SAT variable: 7
             /             \
         true               false
          │                   │
          ▼                   ▼
       Yes, there          No Wumpus
       is a Wumpus         in this cell

   Reverse map: variable 7 -> "Wumpus at (0, 1)?"
```

In a SAT clause, `7` means the question is true and `-7` means its answer is
false. Asking for the same cell and fact again must return variable `7`; a
different fact, such as "pit at (0, 1)?", gets a different variable.

### Forward and reverse maps

These are the same mapping used in opposite directions:

```text
Forward:  (0, 1, WUMPUS) -> 7
          "What number represents this fact?"

Reverse:  7 -> (0, 1, WUMPUS)
          "Which fact does this number represent?"
```

The forward map reuses the same variable number whenever a fact is requested.
The reverse map translates a SAT result back into a cell and fact the agent can
understand.

## Reasoning workflow

```text
Initialize variable maps and world rules
                  │
                  ▼
       Agent visits a cell and senses
                  │
                  ▼
       Add percept facts to the KB
                  │
                  ▼
     Ask SAT solver what must be true
       ┌──────────┼───────────┐
       ▼          ▼           ▼
    Safe cell   Pit found   Wumpus found
       │          │           │
       └──────────┴───────────┘
                  │
                  ▼
          Update knowledge and move
                  │
                  └──────> repeat
```

1. **Map facts to SAT variables.** Give each `(row, column, cell type or percept)` a unique positive variable. Reuse it for the same fact, and keep a reverse map to decode variables.
2. **Add the world rules in `_initialize_kb_with_rules()`.** Mark the start safe; require exactly one Wumpus; forbid a Wumpus and pit in the same cell; connect Wumpus locations to neighboring stenches and pit locations to neighboring breezes. Pits are not restricted to one.
3. **Record percepts in `perceive_and_update_kb()`.** Add both present and absent stench/breeze information. On a scream, account for the Wumpus being dead. Add facts for pits and the Wumpus once their locations are entailed, and mark cells safe when the KB proves they contain neither.
4. **Implement the SAT queries.** In `is_safe()`, `find_pits()`, and `find_wumpus()`, test whether the relevant fact or its negation follows from the KB. Check consistency before trusting an entailment result.
5. **Use `ascii_representation()` to debug.** Show which cell facts are known true, known false, or still unknown.

Add a short comment for each environment rule so it is clear which rule the clauses represent.
