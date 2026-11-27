# Percents (3.66%)


## The one formula (never break it)
**starting number × decimal = ending number**

> [!danger] The #1 percent mistake
> **Never multiply the ENDING number by the percent.** If you know the ending number, **divide** (or type the formula into Desmos and regress).
> *Jacket costs $53 after 6% tax.* ✅ `1.06·x1 ~ 53` → **$50** · ❌ 53 − 0.06·53 = 49.82 (6% of 53 is a different amount than 6% of 50)

## "Of" vs "more/less/increase/decrease"
| Wording | Decimal |
|---|---|
| 20% **of** | × 0.2 |
| 20% **less / decreased by / discount** | × **0.8** (100% − 20%) |
| 20% **more / increased by / tax** | × **1.2** (100% + 20%) |
| **increase 4 by 400%** | 4 × 5 = **20** (not 16) |

## Multiple percents → multiply them, never add
20% discount then 8% tax: `original × 0.8 × 1.08 = P` → original = **P / (0.8 · 1.08)**.
Each ending number becomes the next starting number. (Adding 0.8 + 0.08 is nonsense.)

## Word-chain percents → translate, then list regression
"x **is** 300% of y, x **is** 0.05% of z, z **is** q% of y. Find q/1000."
- Replace **"is" with "="**. Works in every word problem.
- `[x1, x1, z1] ~ [300% of y1, 0.05% of z1, q% of y1]` → q → q/1000 = **600**
- Desmos error? You probably **defined** a variable on another line (x = …). Delete it, because regression only solves *undefined* constants.
- Flashcard version: *a is 2,241% of (b + c), b is 83% of c; what % of b is a?* → `[a, b, x1% of b] ~ [2241% of (b+c), 83% of c, a]` → **4941**

## Mixture questions (less common)
**(conc₁)(amt₁) + (conc₂)(amt₂) = (conc_total)(amt₁ + amt₂)**
25% solution added to 3 L of 10% to make 15%: `0.25x1 + 0.1·3 ~ 0.15(x1 + 3)` → **1.5 L**
No formula? Reason backwards: concentration = saline amount ÷ total liters.

## Process
Write it as an equation **before** calculating → mark which number is the **start** and which is the **end** → Desmos.

Related: [[Unit Conversion]] · [[Function Word Problems]] · [[Regression]] · [[Trigger Map]]
