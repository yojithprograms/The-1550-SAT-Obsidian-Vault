# Desmos Theory: Meeting Conditions


> [!important] The one idea behind every hard Desmos question
> **List every condition in the question. Make each one true in Desmos. Whatever's left is the answer.** All the Desmos tricks just help you meet conditions *faster*.

## How to think through a scary question with no familiar pattern
Example: q(x) = a(x − 9)² ± 87(x − 9) + b, with **a > b > 87**, **h = q(639)**, **k = q(−621)**. Find 9^(k−h)-ish expression.
1. **Count the conditions:** b > 87 · a > b · h = q(639) · k = q(−621) → 4 conditions.
2. **Meet them literally.** Pick b = 88 and a = 89. Nothing says integers, and any values that satisfy the inequalities work.
3. Define `q(x) = …`, then **`h = q(639)`, `k = q(-621)`** with the **constant on the LEFT** (`q(639) = h` won't define h).
4. Type the target expression → **630**.
5. **Check:** change a and b to other valid values. The answer doesn't change. If it does change, a condition is missing.

**Don't overthink.** No hidden insight needed. Conditions met = correct answer.

Related: [[Regression]] · [[Hard Question Checklist]] · [[00 Desmos Course Overview]]
