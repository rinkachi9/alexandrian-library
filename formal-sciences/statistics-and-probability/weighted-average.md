# Weighted average

## Summary

A weighted average is a mean in which each value counts in proportion to a weight, such as an amount of money, a number of units or a length of time. The ordinary arithmetic mean is the special case where every weight is equal. Finance uses weighted averages everywhere: portfolio returns, the cost of capital, shares outstanding, inventory cost and the average price of a trading day. Using a simple average where the quantities differ in size gives a wrong answer, often by a large margin.

## Prerequisites

- Arithmetic and the idea of a sum. No statistics background is assumed.

## Core concepts

### Definition

For values x₁, ..., xₙ with non-negative weights w₁, ..., wₙ (not all zero):

```text
weighted average = (w1 x1 + w2 x2 + ... + wn xn) / (w1 + w2 + ... + wn)
```

If the weights are *normalized*, meaning they are shares that add up to 1, the denominator is 1 and the average is simply the sum of weight times value. The arithmetic mean is the case where every weight equals 1/n.

### Analogy

A seesaw with weights placed at different points along a ruler. The point where it balances is the weighted average of the positions: a heavy weight pulls the balance point towards itself, and two equal weights balance halfway between them. The analogy holds exactly, because the weighted average is the center of mass. It breaks only when weights are negative, as with a short position in a portfolio, which has no physical counterpart on a seesaw.

### Mechanism

Three steps:

1. Choose the weight that measures how much each value matters for the question asked: money invested, units bought, days outstanding, shares traded.
2. Multiply each value by its weight and add the products.
3. Divide by the sum of the weights, or skip this step if the weights are already shares of 1.

The choice of weight is the whole decision. The same returns weighted by money invested give the portfolio return, and weighted equally give the return of an equally split portfolio, which is a different portfolio.

```mermaid
flowchart LR
  V[Values: returns, prices, costs] --> M[Multiply each value by its weight]
  W[Weights: money, units, time, volume] --> M
  M --> S[Sum of products]
  W --> SW[Sum of weights]
  S --> A[Weighted average = sum of products / sum of weights]
  SW --> A
```

The diagram shows that the weights enter twice: once in the products and once in the divisor.

### Uses in finance

| Use | Value | Weight | Home note |
| --- | --- | --- | --- |
| Portfolio return | Return of each holding | Money in each holding at the start | [Risk and return](../../applied-sciences/finance-and-investing/portfolio-management/risk-and-return.md), [diversification](../../applied-sciences/finance-and-investing/portfolio-management/diversification.md) |
| Cost of capital (WACC) | Cost of equity, after-tax cost of debt | Market value of equity and debt | [WACC](../../applied-sciences/finance-and-investing/corporate-finance/wacc.md) |
| Weighted average shares outstanding | Number of shares in each part of the year | Fraction of the year | [Earnings per share](../../applied-sciences/finance-and-investing/fundamental-analysis/earnings-per-share.md) |
| Weighted average inventory cost | Purchase price of each batch | Units in the batch | [Expenses](../../applied-sciences/finance-and-investing/accounting-basics/expenses.md) |
| VWAP (volume-weighted average price) | Price of each trade | Volume of the trade | [Order types and the order book](../../applied-sciences/finance-and-investing/financial-markets/order-types-and-order-book.md) |

### Weighted harmonic and geometric means

Not every average of rates is arithmetic. The *harmonic mean* is the right one for averaging prices when a fixed amount of money is spent each time, because the number of units bought varies: this is why the average cost per unit in [dollar-cost averaging](../../applied-sciences/finance-and-investing/portfolio-management/dollar-cost-averaging.md) is below the simple average price. The *geometric mean* is the right one for compounding returns over time, because returns multiply rather than add. Both have weighted forms that follow the same logic: weight each term by how much it matters.

## Worked example

Four finance cases, each comparing the weighted answer with the naive simple average.

```python
# Python 3.12. Weighted versus simple averages in four finance cases.
def wavg(values, weights):
    return sum(v * w for v, w in zip(values, weights)) / sum(weights)
# 1. Portfolio return: 80,000 in stocks returning 8%, 20,000 in bonds returning 3%
print("portfolio:", f"{wavg([0.08, 0.03], [80_000, 20_000]):.1%}", "simple:", f"{(0.08 + 0.03) / 2:.1%}")
# 2. Weighted average shares: 1,000,000 shares for 9 months, 1,200,000 for 3 months
print("shares:", f"{wavg([1_000_000, 1_200_000], [9, 3]):,.0f}")
# 3. Inventory: 100 units at 10.00, 300 units at 12.00
print("unit cost:", f"{wavg([10.0, 12.0], [100, 300]):.2f}", "simple:", f"{(10 + 12) / 2:.2f}")
# 4. VWAP of three trades: (price, volume)
trades = [(50.0, 200), (50.5, 1_000), (49.8, 300)]
print("VWAP:", f"{wavg([p for p, _ in trades], [v for _, v in trades]):.2f}")
```

Output:

```text
portfolio: 7.0% simple: 5.5%
shares: 1,050,000
unit cost: 11.50 simple: 11.00
VWAP: 50.29
```

The portfolio earned 7.0%, not 5.5%, because four fifths of the money was in stocks. The company had 1,050,000 shares on average, which is the denominator of earnings per share for the year. The inventory cost 11.50 per unit because most units were bought at the higher price. The VWAP of 50.29 is pulled towards 50.5, where most of the volume traded. The values are invented for illustration.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Portfolio return: weighted versus simple average (%)"
  x-axis ["Stocks", "Bonds", "Simple average", "Weighted average"]
  y-axis "Return (%)" 0 --> 9
  bar [8.0, 3.0, 5.5, 7.0]
```

## Trade offs and when to use it

Use a weighted average whenever the items being averaged differ in size and the question is about the whole: total money, total units, the full year. Use a simple average when each item is one observation of equal interest, such as the typical return of a stock across years when you want to know what one year usually looks like. A weighted average hides dispersion as much as a simple one does, so report the spread alongside it when it matters.

## Common mistakes

- **Averaging rates or ratios without weights.** The average margin of two divisions is not the mean of their margins unless their revenues are equal. Weight by revenue, or divide total profit by total revenue.
- **Mixing weight bases.** Book values in one place and market values in another give a number that answers no question. WACC uses market values for both.
- **Weights that do not add up.** If normalized weights sum to 0.95, five percent of the portfolio has been forgotten.
- **Ignoring Simpson's paradox.** A fund manager can beat a benchmark in every asset class and still underperform in total if the weights differ. Compare like with like by holding the weights fixed.

## Practice

1. A portfolio holds 30,000 in a fund returning 12% and 70,000 in a fund returning 2%. What is the portfolio return?
2. A company has 500,000 shares for six months and 800,000 for the remaining six. What is the weighted average share count?
3. Why does the same set of yearly returns need a geometric mean, not an arithmetic one, to describe growth over the whole period?

### Answers

1. 0.3 × 12% + 0.7 × 2% = 5.0%.
2. 650,000.
3. Returns compound: each year's return applies to the result of the previous years, so they multiply rather than add.

## Further reading

- Investopedia. Weighted Average: What It Is, How It Is Calculated and Used. [Link](https://www.investopedia.com/terms/w/weightedaverage.asp). A short overview with finance examples.
- Freedman, D., Pisani, R. and Purves, R. (2007). *Statistics (4th ed.)*. W. W. Norton. Clear treatment of averages and of Simpson's paradox in its discussion of the Berkeley admissions data.
- Bickel, P. J., Hammel, E. A. and O'Connell, J. W. (1975). Sex bias in graduate admissions: Data from Berkeley. Science, 187(4175), 398-404. [DOI](https://doi.org/10.1126/science.187.4175.398). The classic case of aggregate weights reversing a comparison.
