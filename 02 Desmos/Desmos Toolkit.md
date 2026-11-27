# Desmos Toolkit (11.61%)


Practice on **desmos.com/calculator** or the *Desmos SAT calculator* (green College Board header). They're the same for our purposes. **Always type on the keyboard, never the keypad** (unless you're on an iPad). Practice on the same device you'll test on.

## Graph → click the points
Graph any equation and Desmos shows **x- and y-intercepts, max/min (the vertex), and intersections** with other graphs. Click a point to save it as a constant (`A = (x, y)`) and reuse it.

## Tables
- `+` → **table**. Faster than typing points, and the best way to type them.
- **Zoom fit** (magnifier icon) shows all your points when some are far away. **Home** resets the scale; a messed-up scale causes mistakes.
- **Add regression** (under the table): linear, quadratic, exponential (and cubic). Anything else → **custom regression** (see [[Regression]]).

## Edit list (gear icon)
- **Duplicate.** Copy/paste is disabled on Bluebook, so this is your copy-paste. Change the color of the duplicate so you can tell them apart.
- **Delete all.** **Toggle** equations on and off with the circle icon.
- **Table button** on an equation (only when one side is y or just x) → generates points → regression.

## Fraction button
Any decimal output → press the fraction icon to the left → exact fraction. It also simplifies fractions.

## Sliders and constants
- A **constant** is any letter **except lowercase x, y, e** (e = 2.718…). Capital X is a constant.
- Type `c = 2` → slider. Change one slider and every equation using c updates.
- You can edit slider bounds (for example up to 1000). James usually just **types values manually** rather than dragging.
- Desmos IQ: `(2, d)` in a table errors until you define d.

## Built-in functions
`mean([…])` · `median([…])` · `stdev([…])` · `gcd(…)` / `gcf` · `distance(A, B)` · `midpoint(A, B)`
- Circle: graph it, click its **max and min** → `distance` = diameter, `midpoint` = center.
- **`%` (shift-5) auto-inserts "of"**: `50% of 2`. **Keep answers in percent** so you never forget to convert decimals back. `x1% of 2 ~ 1` → 50.

## Typing shortcuts
| Want | Type |
|---|---|
| exponent | `^` (shift-6). Multiple terms in the exponent → open with `(` |
| multiply | `*` |
| whole numerator | **highlight it, then `/`** (or parentheses) |
| ≤ ≥ | `<=` `>=` |
| √ | `sqrt` · `cbrt` · `nthroot` |
| π | `pi` |
| mixed number | `1 1/3` (with a space) |

## Functions
Define `f(x) = 3x + 4` → `f(2)` evaluates it. Build on it: `h(x) = f(x)·2 + 5`, `h(3)`.
Transformations draw themselves: `f(x+2)` is shifted left 2.
(Shifts: f(x − 2) right 2 · f(x + 2) left 2 · f(x) − 2 down 2 · f(x) + 2 up 2.)

> [!danger] Degrees trap
> Desmos defaults to **radians**. If the question says degrees, go to **Settings (wrench) → Degrees** *before* typing trig.

## Restrictions `{ }`
`y = x² {x > 0}` graphs only that domain. Restrictions also work on constants: `{a > 2}`, `{a + c > 2}`, which keeps you from forgetting "a is negative."

Related: [[00 Desmos Course Overview]] · [[Regression]] · [[Desmos Theory]] · [[Single Variable Data]]
