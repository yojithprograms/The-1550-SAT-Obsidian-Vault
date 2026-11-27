# Regression (9.85%)


**Regression format:** turn the variables into constants (x → x1, y → y1) and replace `=` with `~`. Desmos then **estimates the undefined constants** that make both sides equal.

---

## PART 1: Table regression
### When to use a table
**Any time the question gives or implies POINTS.** That includes:
- explicit points like (2, 3) and (6, 1), a table of x/y values, or points you can read off a graph
- **f(2) = 3 → the point (2, 3)**

### The 3 steps
1. `+` → table → **type in the points.**
2. **Type the equation** that goes through them.
3. **Convert to regression format:** make the variables **match the table headings** (`x1`, `y1`; g(x) → `y1`) and change `=` → `~`.

Then use the constants. To evaluate the function, **duplicate the line, change it back to `g(x) = …` with the found constants**, and type `g(-6) + g(-2)`.

### Built-in "add regression" (under the table)
Linear (mx + b), quadratic (ax² + bx + c), exponential (a·bˣ). The **only** types the SAT needs. Anything else, type it yourself (custom).
- 2 points on a line → linear → slope −0.5 ✔ · (0, 1), (1, 4)… exponential → b = 2 ✔

### Equations to memorize for custom regression
| Situation | Type |
|---|---|
| Circle | `(x1 − h)² + (y1 − k)² ~ r²` |
| Exponential (general, more robust than the button) | `y1 ~ a·b^(x1) − c` |
| **Quadratic with a known VERTEX** | `y1 ~ a(x1 − h)² + k` with **h and k typed in** (vertex (−2, 3) → `a(x1 + 2)² + 3`) |

> The plain quadratic button **ignores the vertex you were given**. Use vertex form so the vertex is forced. (Trigger: "maximum height is…" or "vertex at…")

### Constants in points
Point (2c, 350) → Desmos errors → **define c = 2** (any number). If the answer is the same for any c, you're done (b = 11 for every c).

### Standard form (ax + by = c) gives all zeros?
With infinitely many valid combinations, Desmos returns the **smallest absolute values (0, 0, 0)**. **Fix one constant** (b = 3), solve for the rest, and compare with the choices.

### Don't type the point you're trying to find
Finding k in (k, 0)? **Leave that point out of the table.** Find the curve from the other points, convert back to a normal equation, then intersect with y = 0 → **k = −8**.
- x and y on the same side of a regression won't graph, but **it still solves**. Duplicate and convert back to `=` to see the graph.

### Regression didn't fit? (R² ≠ 1, curve misses the points)
The SAT says the curve passes through the points, so a fit must exist. **Add a tiny number** like `+0.00001` to the equation (try minus if plus fails). R² becomes 1 and the curve hits the points. Then read the answer (largest x-intercept = **179**).
- **R² = 1** means the curve passes exactly through every point.

### The 3 most common regression mistakes
1. **Table mismatch:** the equation says `x1`/`y1` but your points are in the x₂/y₂ table (or the reverse). Headings must match.
2. **A constant already defined** elsewhere (b = 2 left over). Desmos won't solve for it. Delete it or rename it.
3. **Too few points:** you need **at least as many points as unknown constants** (circle: 3 points for h, k, r; vertex form with h, k given: 1 point for a).

Constant names don't matter (h, k, r or q, w, i all work). Any letter except lowercase **x, y, e** is a constant. Add a subscript (`x1`) to turn a variable into a constant.

---

## PART 2: Regression without a table
### = vs ~
- **`=`** graphs something or assigns a value (`a = 2`, `f(x) = …`).
- **`~`** asks Desmos to **estimate undefined constants** so both sides match. **No lowercase x, y, e** (use x1, capital X, a, p, q, anything).
- `2x1 + 3 ~ 5` → x1 = 1. Same answer as graphing the vertical line.

### How Desmos searches (why it gives ONE answer)
It starts at 0 and tries integers outward (0, 1, −1, 2…) before decimals. It **returns the first solution: the smallest absolute value.**
> [!warning] Don't use regression when the question needs multiple solutions
> "How many solutions," "greatest/least solution," "all possible values" → **graph it** instead.

### Systems → list (bracket) regression
`[x1 + y1, x1² + y1²] ~ [10, 58]` → keep the **order matched** on both sides. Works for 3+ equations too.
**Everything must be on ONE line.** Two separate regression lines don't solve together.

### Meet EVERY condition
- "The graphs intersect at (q, 19)" → **set y1 = 19** (or put 19 in the list). Otherwise Desmos picks y1 = 1 and gives the wrong w (247 instead of **13**).
- Constraints: add `{p > 1}{t > 1}` to the regression line, or define one constant to a valid value (p = 2).

### "True for ALL values of x" → simulate x being everything
The question wants **constants** (a, b, c), not x. Define **`x1 = [1...10]`** (or `[1,2,3]`, `[-10...10]`, `random(100)`). Desmos finds the a, b, c that work for **every** x.
- `(2x1 + 3)(3x1 + 5) ~ a·x1² + b·x1 + c` with `x1 = [1...10]` → b = **19**
- "x ≠ 2/a" → just **don't include** the excluded value in the list.
- "**Can be rewritten as**" means `=`. Same pattern. Then check which choice comes out an integer (45/k = −1 → D).

### Don't over-define
Defining **both** p = 2 and t = 2 makes the system impossible, and Desmos returns garbage. **Give just enough information** (define one), then **plug the result back in** to confirm both sides match. Change p to 3 or 5. If n stays the same, it's confirmed.

### Function inside regression
Define `f(x) = sqrt(6x + 7)` first → `f(a) ~ -98`… → fraction button.

### Pattern: "If [equation], what is [expression]?"
**Always regression.** `3x1 − y1 ~ 12` → next line: `8^(x1) / 2^(y1)` → **4096**. Any solution of the condition works, so the answer is fixed.

### James's rule
**Predict the whole path before typing.** If you can't, **skip it** and come back. It's a race against time. Use the method you're most confident in. In Module 1 with spare time, verify with a second method.

Related: [[Desmos Toolkit]] · [[Circle Equations]] · [[Function Word Problems]] · [[Isolation]] · [[Trigger Map]]
