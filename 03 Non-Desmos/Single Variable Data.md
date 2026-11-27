# Single (One) Variable Data (2.74%)


## Recognize it
The question asks about **mean, median, mode, min, max, range, or standard deviation**, usually with a dot plot, bar graph, histogram, box plot, or frequency table.

## Desmos first
`mean([…])`, `median([…])`, `stdev([…])`. For "the mean of 700, 1200, 1600, x, … is 1600":
`mean([700,1200,1600,…,x1]) ~ 1600` → done. **Desmos it every time you can.** It's faster and prevents silly mistakes.
Still know the mean formula by hand (sum ÷ count), since some questions need it.

## Definitions
| Measure | What it is | Type |
|---|---|---|
| Mean | sum ÷ number of values. The **balance point** of the graph (where you'd put your finger) | Center |
| Median | the middle value after sorting. With an even count, average the 2 middle values | Center |
| Mode | most common value (never seen tested) | Center |
| Range | max − min | Spread |
| Standard deviation | how much the data **varies from the mean**: spread out = high, clumped = low | Spread |

## Mean vs median: outliers
- **The mean is NOT resistant to outliers. The median is.**
  - [1,2,3,4] → mean 2.5, median 2.5 · add 200 → **mean 42**, median 3
- That's why "average household income" uses the **median** (billionaires skew the mean).
- Classic question: *add a large outlier* → **the mean changes a lot, the median barely changes (or stays the same)**. Still verify by calculating.

## Transformations
| Do this to every value | Mean / median | SD / range |
|---|---|---|
| **Add or subtract** a number | shifts by that amount | **no change** (same shape) |
| **Multiply or divide** | scales | **scales** (gaps get wider or narrower) |

## Reading the graphs
- **Dot plot / bar graph:** how many of each category or value.
- **Histogram ≠ bar graph.** Each bar is a **range** of numbers (0–20, 20–40…). You **don't know the exact values** inside a bar.
  - "Greatest possible mean" → assume every value sits at the **top** of its bin. "Least" → at the **bottom**.
- **Box plot:** middle line = **MEDIAN** (not mean), left whisker = min, right whisker = max. That's all that's ever tested.
- **Frequency table:** the frequency column is **how many times** a value appears. It is **NOT a value**.

> [!danger] The frequency table trap
> James says *every one of his students* has missed a frequency-table SD question once. People treat the frequency column as data values. **Fix:** mentally sketch the dot plot from the table first, then judge the shape.

## Standard deviation by eye
Don't type in 22 numbers. **SD is about the shape only**, not where the data sits. Spread out = higher. Clumped near the mean = lower.

## Worked example (video): pulse before/after exercise
After is more spread out, so SD₂ > SD₁. Both B and D said that. **Then check range:** 88 − 56 = 32 and 112 − 80 = 32 → equal → **D**.

> [!warning] Process lesson
> Most people pick the first choice that matches the first fact and stop. **Check every part of every choice.** Misreading is the #1 silly mistake in math, so read the whole question unless you're *certain* you know the pattern.

Related: [[Two Variable Data]] · [[Probability]] · [[Generalization]] · [[Trigger Map]]
