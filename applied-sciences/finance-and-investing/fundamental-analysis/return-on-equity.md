# Return on equity

## Summary

Return on equity (ROE) is net income divided by average shareholders' equity: the profit a company earns on each unit of capital its owners provided or left in the business. It creates value only when it exceeds the cost of equity, the return shareholders could get elsewhere at similar risk. A high ROE can come from good margins, efficient use of assets or simply more debt, and the DuPont split shows which. ROE also caps how fast a company can grow without new capital: sustainable growth equals ROE times the share of profit retained.

*This note is educational. It is not investment advice.*

## Prerequisites

- [Income and profit](../accounting-basics/income-and-profit.md) and [equity](../accounting-basics/equity.md).
- [Financial ratios](financial-ratios.md), which gives the formula and the three-step DuPont split.
- [Debt-to-equity ratio](debt-to-equity-ratio.md), for the leverage factor.

## Core concepts

### Definition

```text
ROE = net income attributable to common shareholders / average common equity
average common equity = (opening equity + closing equity) / 2
```

Net income is a flow over the year and equity is a balance at a date, so the average of the opening and closing balance matches the two. Preferred dividends are subtracted from the numerator and preferred equity from the denominator. The three-step DuPont split (margin × turnover × equity multiplier) is in [financial ratios](financial-ratios.md#the-main-ratios).

### Analogy

ROE is the yield on the owner's own money in a rental flat. Rent minus all costs, divided by the down payment, is the owner's return. A bigger mortgage and smaller down payment raises that return, as long as rent covers the interest, and it also raises the chance of losing the flat. The analogy breaks because a company's equity is a book figure that can shrink through buybacks while the business stays the same, which a down payment cannot.

### Mechanism

**Five-step DuPont.** Splitting the margin further separates operations from financing and tax:

```text
ROE = (NI / EBT) x (EBT / EBIT) x (EBIT / Revenue) x (Revenue / Assets) x (Assets / Equity)
       tax burden   interest burden  operating margin   asset turnover      equity multiplier
```

Tax burden is the share of pre-tax profit kept after tax. Interest burden is the share of operating profit (EBIT) left after interest. The other three are the operating story and the leverage factor.

```mermaid
flowchart LR
  ROE[ROE] --> TB[Tax burden NI/EBT]
  ROE --> IB[Interest burden EBT/EBIT]
  ROE --> OM[Operating margin EBIT/Revenue]
  ROE --> AT[Asset turnover Revenue/Assets]
  ROE --> EM[Equity multiplier Assets/Equity]
  IB --> F[Financing]
  EM --> F
  OM --> O[Operations]
  AT --> O
  TB --> T[Tax]
```

The diagram groups the five factors: two describe operations, two describe financing and one describes tax. Leverage enters twice with opposite signs: debt raises the equity multiplier and lowers the interest burden.

**ROE, ROA and ROIC.**

| Ratio | Formula | Answers |
| --- | --- | --- |
| ROE | Net income / average equity | What owners earn on book equity |
| ROA | Net income / average assets | What all assets earn, after interest (mixes operations and financing) |
| ROIC | EBIT × (1 - tax rate) / (debt + equity - cash) | What the operating business earns on all capital, independent of financing |

ROIC is compared with [WACC](../corporate-finance/wacc.md), ROE with the cost of equity. A company with ROIC below WACC can still show a high ROE if it borrows enough, which is why analysts look at ROIC when judging the business and at ROE when judging the shareholders' outcome.

**Sustainable growth.** If a company keeps its D/E constant and issues no shares, equity grows only through retained earnings, and so can assets and sales:

```text
g = ROE x retention ratio,   retention ratio = 1 - dividends / net income
```

**Value creation.** The spread ROE minus cost of equity, times equity, is the residual income that owners earn above their [hurdle rate](../corporate-finance/hurdle-rate.md). A firm with 12% ROE and an 11% cost of equity barely creates value; growth at that spread adds little, and growth below it destroys value.

**What inflates ROE.** More debt raises the equity multiplier. [Share buybacks](../corporate-finance/share-buybacks.md) shrink equity, which lifts ROE even when profit does not change. Write-offs of goodwill shrink equity too. Taken to the limit, negative equity produces a negative or infinite ROE that means nothing.

## Worked example

An invented company: revenue 1,000, EBIT 150, interest 30, tax 19%, average assets 1,200, equity 480 at the start and 520 at the end of the year, average debt 400, average cash 50, dividends 38.88 (all in millions).

```python
# Python 3.12. ROE with average equity, the five-step DuPont split, ROA, ROIC and sustainable growth.
revenue, ebit, interest, tax_rate = 1000.0, 150.0, 30.0, 0.19
ebt = ebit - interest
net_income = ebt * (1 - tax_rate)
assets_avg = 1200.0
equity_open, equity_close = 480.0, 520.0
equity_avg = (equity_open + equity_close) / 2
debt_avg, cash_avg = 400.0, 50.0
dividends = 38.88

roe = net_income / equity_avg
tax_burden = net_income / ebt
interest_burden = ebt / ebit
ebit_margin = ebit / revenue
turnover = revenue / assets_avg
multiplier = assets_avg / equity_avg
print(f"net income {net_income:.2f}  ROE {roe:.2%}")
print(f"DuPont: {tax_burden:.3f} x {interest_burden:.3f} x {ebit_margin:.3f} x {turnover:.3f} x {multiplier:.3f}"
      f" = {tax_burden * interest_burden * ebit_margin * turnover * multiplier:.2%}")
roa = net_income / assets_avg
invested = debt_avg + equity_avg - cash_avg
roic = ebit * (1 - tax_rate) / invested
print(f"ROA {roa:.2%}  ROIC {roic:.2%}")
retention = 1 - dividends / net_income
print(f"retention {retention:.0%}  sustainable growth {roe * retention:.2%}")
```

Output:

```text
net income 97.20  ROE 19.44%
DuPont: 0.810 x 0.800 x 0.150 x 0.833 x 2.400 = 19.44%
ROA 8.10%  ROIC 14.29%
retention 60%  sustainable growth 11.66%
```

Reading: a 15% operating margin and a turnover of 0.83 give a modest operating return; the equity multiplier of 2.4 more than doubles it, and interest takes back 20% of EBIT. ROE of 19.4% looks strong, ROIC of 14.3% is the operating truth. Retaining 60% of profit, the company can grow about 11.7% a year at constant leverage.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Three return measures for the example company"
  x-axis ["ROA", "ROIC", "ROE"]
  y-axis "Percent" 0 --> 25
  bar [8.1, 14.29, 19.44]
```

## Trade offs and when to use it

ROE is the most direct measure of what the business earns for its owners, it is easy to compute and it links to valuation through P/B = ROE × P/E (see [book value and price-to-book](book-value-and-price-to-book.md)). It rewards leverage and buybacks, it fails with small or negative equity, and it uses book equity, which understates capital in intangible-heavy firms. Use it with the five-step DuPont split, with ROIC, and with D/E over several years.

## Common mistakes

- **Using year-end equity in a growing company.** It understates ROE if equity grew, and overstates it if equity shrank.
- **Praising a high ROE without checking leverage.** Look at the equity multiplier and interest burden.
- **Missing buyback effects.** ROE can rise for years while net income is flat.
- **Comparing ROE with zero instead of with the cost of equity.** An 8% ROE against a 10% cost of equity destroys value.
- **Applying ROE to companies with negative equity.**

## Practice

1. Net income 60, equity 280 at the start and 320 at the end of the year. What is ROE?
2. Tax burden 0.75, interest burden 0.9, operating margin 10%, turnover 1.5, equity multiplier 2. What is ROE?
3. ROE 15%, payout ratio 40%. What is the sustainable growth rate?
4. Two companies have ROE of 18%. One has an equity multiplier of 1.3, the other of 4.5. Which ROE is of higher quality, and why?

### Answers

1. 60 / 300 = 20%.
2. 0.75 × 0.9 × 0.10 × 1.5 × 2 = 20.25%.
3. 15% × 0.6 = 9%.
4. The one with a multiplier of 1.3: its return comes from operations, while the other depends on leverage that raises risk.

## Further reading

- Investopedia. Return on Equity (ROE): Calculation and What It Means. [Link](https://www.investopedia.com/terms/r/returnonequity.asp). Formula, uses and pitfalls.
- Koller, T., Goedhart, M., Wessels, D. (2020). *Valuation: Measuring and Managing the Value of Companies (7th ed.)*. Wiley. ROIC versus ROE and the link between return, growth and value.
- Damodaran, A. (2012). *Investment Valuation (3rd ed.)*. Wiley. ROE, retention and fundamental growth.
- Brealey, R. A., Myers, S. C., Allen, F. et al. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. The DuPont system and financial analysis.
