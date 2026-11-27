# Must-Know Time Saving Hacks (0.82%, but they show up in the last Module 2 questions)


All of these *can* be done in Desmos, just slowly. These make them nearly instant. Ordered by usefulness.

## 1. Sum and product of solutions (ax² + bx + c = 0)
**Sum = −b/a · Product = c/a**
- Shows up about once every 3 tests, usually as a late hard question.
- 57x² + (57b + a)x + ab = 0, product = k·ab → c/a = ab/57 → **k = 1/57**.
- Where it comes from: add the two quadratic-formula roots and the √ terms cancel → −b/a.
- **Must be in standard form = 0 first.** Example: x(kx − 5) + 4x = 2(x² + 8) → expand and move everything to one side, then read a, b, c.

## 2. Matching rule (linear systems, standard form, x and y lined up)
Make fractions from matching coefficients: a₁/a₂, b₁/b₂, c₁/c₂.
| Condition | Rule |
|---|---|
| **Infinitely many** | a₁/a₂ = b₁/b₂ = c₁/c₂ (same line) |
| **No solution** | a₁/a₂ = b₁/b₂ ≠ c₁/c₂ (same slope, different intercept: two cars at the same speed, never meeting) |
| **One** | anything else |
- ax + by = 12 and 2x + 8y = 60 (infinite) → a/2 = b/8 = 12/60 → a = 0.4, b = 1.6 → a/b = **1/4**.
- **Alternative:** graph the fully known equation, grab 2 points → table → `a·x1 + b·y1 ~ 12`.
- **Constants in both equations (hardest version):** isolate y in both, set them equal: `(right side 1) ~ (right side 2)` with `x1 = [1...10]` and `{a > 0}` if needed → then compute a − b.

## 3. The discriminant: b² − 4ac (when Desmos struggles)
- **> 0 → 2 real solutions · = 0 → 1 · < 0 → 0**
- Comes up when solving graphically is impractical (curves that are hard to read). A question like this appears **about every month**.
- Put the system into **one** quadratic = 0 first: y = 3 and y = ax² + b → ax² + (b − 3) = 0 → D = 0² − 4a(b − 3). Then **plug the choices for a, b into D** and keep the one that's > 0.
- Memory: it's the part under the √ in the quadratic formula, behind the ±.

## 4. The vertex 3 ways (no graph needed)
1. **x = −b/(2a)** (don't confuse with −b/a = the sum) → x² − 14x… → **7**.
2. **Average two x-values with the same y** (parabolas are symmetric). Factored (x − 14)(x + 19) → roots 14, −19 → **−2.5**.
3. **Vertex form** a(x − h)² + k → (h, k). Convert without completing the square: `x1² − 14x1 + 22 ~ a(x1 − h)² + k` with `x1 = [1...10]`. Sign: (x **+** 2)² → h = **−2**.
- Completing the square by hand is **never required**. Regression does it.

Related: [[Number of Solutions]] · [[Regression]] · [[Interpretation]] · [[Process Rules]] · [[Trigger Map]]
