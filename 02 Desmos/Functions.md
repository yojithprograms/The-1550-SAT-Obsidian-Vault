# Functions (2.27%)


## Pattern
**Define the function with "=" and Desmos does every operation for you.**
- `f(x) = (x + 3)/2` → `f(-1)` = 1
- `g(x) = 2x − 1`, `h(x) = …g(x)…` → `h(0)`. Nested and combined functions all work.
- `f(x + 3)` draws the shift for you. No need to memorize transformations (but: f(x − 2) right, f(x + 2) left, f(x) ± 2 up/down).

## How Desmos thinks
`f(x) = …` makes **f(something)** a stand-in: Desmos substitutes whatever is in the parentheses for x.
- Typing `f(1)` **without** defining f → Desmos treats f as a constant → nonsense.
- You must use **"="** to define a function. "~" is regression (estimating), not a definition.

## Function expression questions
f(x) = −2x + 5, which choice equals f(−x)…? → it's an [[Equivalent Expressions]] question: graph the expression and the choices and match them. Spot it quickly (y-intercept 5 → B), then **verify in Desmos**.

## Desmos IQ traps (flashcards)
- `f(x1 − 4) ~ 5x1 − 8` with **f undefined** → Desmos treats f as a number → wrong. Define f first.
- Regression on table points: use `y1 ~ 2x1 + 3`, **not** `f(x1) ~ …`. Match the column headers.
- `f(x) = 2x² + 3x + 3` and `f(a) ~ f(a + 2)` → a = −1.75 (where two outputs are equal).

Related: [[Function Display Questions]] · [[Function Word Problems]] · [[Regression]] · [[Desmos Toolkit]]
