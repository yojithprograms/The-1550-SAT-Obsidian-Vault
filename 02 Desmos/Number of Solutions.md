# Number of Solutions (6.06%)


**Usually a late Module 2 question, and there's one on every test.** Hard for most students, easy if you do this.

## Recognize it
"How many solutions…", "no solution", "infinitely many solutions", "exactly one solution", or "for what value of k does the system have…"

## Pattern: count the touches
| Graph | Solutions |
|---|---|
| Never touch | **0 (no solution)** |
| Touch once | **1** |
| Touch twice | **2** |
| One on top of the other | **infinite** |

## Steps
1. **ALWAYS make it two graphs.** One equation? Put the left side on one line and the right side on another: `y = (left)`, `y = (right)`. Even `= 0` → `y = 0`; `= 4` → `y = 4`.
2. A constant (k, c, t) → **make it a slider**. Don't write `y = t` without defining t, or Desmos treats t like x.
3. **Answer choices given? Plug them in** instead of sliding.
4. No choices → slide until the condition is met. Narrow it down: between 0.2 and 0.3 → try 0.25.
5. **Zoom in to confirm.** Lines that look identical from far away can be parallel (no solution) up close.

> [!danger] Why not graph it as one equation (vertical lines)?
> When there are no vertical lines, it could be **no solution OR infinitely many**. Both look identical (blank). *x + 2 = x* (none) and *x + 2 = x + 2* (infinite) both show nothing. Two separate graphs show the difference.

## Faster algebra shortcuts (from [[Time Saving Hacks]])
- **Linear systems:** no solution → x/y coefficient ratios equal and the constant ratio different. Infinite → **all** ratios equal (matching rule).
- **Quadratics:** discriminant b² − 4ac: > 0 → 2 solutions, = 0 → 1, < 0 → 0.
- One equation with an unknown constant and infinite solutions → regression with `x1 = random(100)` or `x1 = [1...10]`.

Related: [[Systems of Equations]] · [[Process Rules]] · [[Hard Question Checklist]] · [[Trigger Map]]
