# Working capital

## Summary

Working capital is the money tied up in running the business day to day: current assets (cash, receivables, inventory) minus current liabilities (suppliers, short-term debt, accrued wages). Positive working capital is a cushion for paying bills due within a year, and it is also capital that earns nothing while it sits in stock or in unpaid invoices. The cash conversion cycle measures how many days cash is locked up between paying suppliers and collecting from customers. A growing company with a long cycle needs more cash every year even when it is profitable.

*This note is educational. It is not accounting or investment advice.*

## Prerequisites

- [Assets](../accounting-basics/assets.md) and [liabilities](../accounting-basics/liabilities.md).
- [Financial statements](financial-statements.md).

## Core concepts

### Definition

- **Current assets** are assets the company expects to turn into cash, sell or use up within its normal operating cycle or within twelve months, plus cash itself (IAS 1, paragraph 66). Typical items, in order of liquidity: cash and cash equivalents, short-term investments (marketable securities), trade receivables, inventory, prepaid expenses.
- **Current liabilities** are obligations due within twelve months or the operating cycle: trade payables, accrued expenses (wages, taxes), the current portion of long-term debt, short-term loans, deferred revenue.
- **Net working capital (NWC)** = current assets - current liabilities.
- **Operating working capital** (non-cash working capital) = (receivables + inventory + prepaid) - (payables + accrued expenses). It leaves out cash and interest-bearing debt, because those are financing decisions, not operations. Valuation and [free cash flow](free-cash-flow.md) use this version.

### Analogy

Working capital is the stock of a market stall. The trader buys vegetables in the morning with cash, sells some on credit to a regular restaurant, and pays the wholesaler at the end of the week. Money is tied up in the crates and in the restaurant's tab, and the wholesaler's credit frees some of it. The analogy breaks for large companies, where the cycle runs for months and receivables can be sold (factoring) or financed by a bank.

### Mechanism: the cash conversion cycle

Cash leaves when suppliers are paid and returns when customers pay. The gap in days is the *cash conversion cycle* (CCC):

```text
DIO = inventory / cost of goods sold x 365     days inventory outstanding
DSO = receivables / revenue x 365              days sales outstanding
DPO = payables / cost of goods sold x 365      days payables outstanding
CCC = DIO + DSO - DPO
```

The cycle below reads left to right: cash buys stock, stock becomes a sale, the sale becomes a receivable and returns as cash. Supplier credit offsets part of the loop.

```mermaid
flowchart LR
  C[Cash] -->|buy materials| I[Inventory]
  I -->|DIO: sell| R[Receivables]
  R -->|DSO: collect| C
  S[Supplier credit: DPO] -.->|delays payment| C
```

### Change in working capital and cash

When operating working capital rises, cash is absorbed even though profit is unchanged: inventory bought or sales not yet collected are cash out of the bank. A fall releases cash. That is why the cash flow statement adjusts net income for changes in receivables, inventory and payables, and why fast growth with a long cycle can starve a profitable company of cash. The calculation is in [free cash flow](free-cash-flow.md).

### Negative working capital

Some businesses collect before they pay. A supermarket sells stock within days for cash or card, while it pays suppliers after 30 to 60 days. Its operating working capital is negative, and growth releases cash instead of absorbing it: suppliers finance the expansion. Subscription software paid annually in advance (deferred revenue) works the same way. Negative working capital is a strength in these models and a warning sign in others, where it means unpaid bills piling up (see [liquidity](liquidity.md)).

## Worked example

Two companies with the same revenue of 1,200 (thousands). The figures are invented for the example.

```python
# Python 3.12. Cash conversion cycle for a manufacturer and a grocery retailer.
def ccc(revenue, cogs, inventory, receivables, payables, days=365):
    dio = inventory / cogs * days      # days inventory outstanding
    dso = receivables / revenue * days # days sales outstanding
    dpo = payables / cogs * days       # days payables outstanding
    return dio, dso, dpo, dio + dso - dpo

for name, args in {
    "manufacturer": (1200, 800, 160, 200, 90),
    "grocer": (1200, 900, 60, 10, 120),
}.items():
    dio, dso, dpo, c = ccc(*args)
    owc = args[2] + args[3] - args[4]
    print(f"{name:12} DIO {dio:5.1f} DSO {dso:5.1f} DPO {dpo:5.1f} CCC {c:6.1f} days, operating WC {owc}")

# Growth effect: revenue up 20%, same days, operating WC grows and absorbs cash.
owc0 = 160 + 200 - 90
owc1 = owc0 * 1.2
print("manufacturer: change in operating WC after 20% growth", round(owc1 - owc0, 1))
```

Output:

```text
manufacturer DIO  73.0 DSO  60.8 DPO  41.1 CCC   92.8 days, operating WC 270
grocer       DIO  24.3 DSO   3.0 DPO  48.7 CCC  -21.3 days, operating WC -50
manufacturer: change in operating WC after 20% growth 54.0
```

The manufacturer waits about 93 days for its cash, and 20% growth ties up another 54 of cash. The grocer is paid about 21 days before it pays its suppliers. The chart compares the three components.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d"
---
xychart-beta
  title "Days in each stage of the cycle (bars: manufacturer, grocer)"
  x-axis ["DIO", "DSO", "DPO", "CCC"]
  y-axis "Days" -30 --> 100
  bar [73.0, 60.8, 41.1, 92.8]
  bar [24.3, 3.0, 48.7, -21.3]
```

## Trade offs and when to use it

Too little working capital risks missed payments, lost discounts and stock-outs. Too much is idle capital that lowers return on capital. Levers: collect faster (shorter terms, invoice discipline, factoring), hold less stock (better forecasting, just-in-time), pay later (longer supplier terms). Stretching suppliers shifts the cost to them, can raise purchase prices, and in the EU is limited by the Late Payment Directive (2011/7/EU), which caps business-to-business terms at 60 days unless agreed otherwise and not grossly unfair.

## Common mistakes

- **Treating positive working capital as always good.** Slow-moving inventory and doubtful receivables inflate it. Check DIO and DSO trends.
- **Mixing cash into operating working capital.** Keep cash and debt out when computing changes for cash flow or valuation.
- **Using year-end balances only.** Seasonal businesses look very different at the peak. Use averages or quarterly data.
- **Forgetting that growth costs cash.** Forecast working capital as days of revenue or cost, not as a fixed amount.

## Practice

1. Inventory 90, COGS 730, receivables 100, revenue 1,000, payables 60. Compute the CCC.
2. Why does a supermarket generate cash when it grows?
3. Operating working capital rises from 300 to 380 in a year. What is the effect on operating cash flow?

### Answers

1. DIO 45, DSO 36.5, DPO 30, CCC 51.5 days.
2. It collects from customers before it pays suppliers, so its operating working capital is negative and grows more negative with sales.
3. It reduces operating cash flow by 80 compared with net income adjusted for non-cash items.

## Further reading

- IFRS Foundation. IAS 1 Presentation of Financial Statements. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-1-presentation-of-financial-statements/). Defines current assets and current liabilities.
- Investopedia. Current assets. [Link](https://www.investopedia.com/terms/c/currentassets.asp). Plain list of current asset items and the ratios built on them.
- Investopedia. Working capital. [Link](https://www.investopedia.com/terms/w/workingcapital.asp). Overview of the formula and its interpretation.
- European Parliament and Council (2011). Directive 2011/7/EU on combating late payment in commercial transactions. [Link](https://eur-lex.europa.eu/eli/dir/2011/7/oj). The legal limit on payment terms in the EU.
- Brealey, R. A., Myers, S. C., Allen, F. et al. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Chapters on short-term financial planning and working capital management.
