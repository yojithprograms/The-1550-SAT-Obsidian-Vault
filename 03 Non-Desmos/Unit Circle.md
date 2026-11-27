# Unit Circle (rare but rising)


Seen on an official test in **May 2025**. In August, College Board added a hard unit-circle question to the question bank, so **expect them more often.**

## The only thing to know
**On the unit circle, the point at angle θ is (cos θ, sin θ).** No need to memorize the chart.
In Desmos: **`(cos(q), sin(q))`** with q as a slider or a typed value. Any letter works, but **not θ, x, or y**, since those are variables.

> [!danger] Radians vs degrees
> No units, or π in the angle → **radians** (the Desmos default). A small ° → switch to **degrees** in settings.

## Angle → point
Type the angle: `(cos(pi/3), sin(pi/3))` → y ≈ 0.866 = √3/2 ✔

## Point → angle
- **Answer choices given:** plug each angle in and see which point lands where it should (H on the line x = −1 → **25π/2**).
- **Otherwise, regression:**
  - Hard example: A = (1, 0), B on the circle, slope of AB = −7/2. Line: `y = -7/2 x + 3.5`.
  - `sin(q) ~ -7/2·cos(q) + 3.5` (x1 → cos q, y1 → sin q) → q → `cos(q)/sin(q)` → fraction button → **45/28**.
  - Known point (0, 1): `[cos(q), sin(q)] ~ [0, 1]`.
  - Need a big angle? Add a restriction like `{q > 2pi}`.

Related: [[Right Triangles]] · [[Circle Characteristics]] · [[Unit Conversion]] · [[Regression]]
