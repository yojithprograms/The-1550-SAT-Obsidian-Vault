# Probability (1.74%)


## Recognize it
- The word **"probability"**, or a **two-way table** with totals. A table almost always means a probability question.

## The only formula
**P = target / total**
- **Total** = what you're drawing **from**. Usually the "given" or "of those who…" part. It is **not** automatically the table's grand total.
- **Target** = what you're looking for, **counted only inside the total**.

> [!danger] The #1 mistake
> Picking the wrong total. Ask: *"Where am I actually drawing from? What do I know for sure?"* That's the total. Then the target **must live inside** it. A 52-card deck can't give you a 14th heart from another deck.

## Type 1: find the probability
"If a person who **recorded at least one dream** is chosen at random, what's the probability they're in **group Y**?"
- Total = every cell for "at least one dream" (1 dream **and** 5+ dreams) = 39 + 125 = 164
- Target = the group Y cells *inside that total* = 11 + 68 = 79 → **79/164**

## Type 2: find a missing table value
"Among Rh-negative people (7, 2, 1, x), P(type B) = 1/9."
- Total = 7 + 2 + 1 + x = 10 + x · Target = 2
- 2/(10 + x) = 1/9 → Desmos → **x = 8**

## Process
Read the whole thing (be a perfectionist) → circle the **given** (that's the total) → find the target inside it → divide.

Related: [[Single Variable Data]] · [[Trigger Map]]
