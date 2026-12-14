# Balance sheet

## Summary

The balance sheet (statement of financial position) lists what an entity owns (assets), what it owes (liabilities) and what is left for the owners (equity) at one date. It always balances, because equity is defined as assets minus liabilities. Items are split into current (due or used within about a year) and non-current, which lets a reader judge in a few minutes whether the entity can pay its bills, how much it relies on debt and how much of its equity rests on hard-to-sell assets.

*This note is educational. It is not accounting or investment advice.*

## Prerequisites

- [Accounting equation](accounting-equation.md).
- [Assets](assets.md), [liabilities](liabilities.md) and [equity](equity.md).

## Core concepts

### Definition

A *balance sheet* is a report of the assets, liabilities and equity of an entity at a reporting date. IFRS calls it the *statement of financial position* (IAS 1), US GAAP the *balance sheet* or *statement of financial condition*, and the Polish Accounting Act *bilans*. It is a stock measure (a snapshot at a moment), unlike the income statement and the cash flow statement, which measure flows over a period (see [financial statements](../corporate-finance/financial-statements.md)).

### Analogy

The balance sheet is a photograph of a warehouse on New Year's Eve: every shelf (asset) is visible, together with a list of who financed each shelf (lenders or owners). It does not show how busy the warehouse was during the year, which is the income statement's job. The analogy breaks because the photograph is not neutral: most items are recorded at historical cost, and many valuable things, such as a brand built in-house, are not in the picture at all.

### Layout

There are two common orders, and both carry the same information.

| Feature | IFRS and Polish practice (typical) | US GAAP (typical) |
| --- | --- | --- |
| Order of assets | Non-current first, then current | Current first, in order of liquidity (cash first) |
| Right side | Equity, then liabilities | Liabilities, then equity |
| Name | Statement of financial position, bilans | Balance sheet |
| Prescribed format | IAS 1 lists minimum line items, not an order; the Polish Accounting Act prescribes a format in Annex 1 | SEC Regulation S-X for listed companies |

Banks and insurers present items in order of liquidity without a current and non-current split, which IAS 1 allows when it gives more reliable information. From 2027 IFRS 18 replaces IAS 1 for presentation. It changes mainly the income statement and keeps the balance sheet structure described here.

```mermaid
flowchart LR
  subgraph A[Assets]
    NCA["Non-current: property, plant, equipment, intangibles, goodwill, long-term investments"]
    CA["Current: inventory, receivables, cash"]
  end
  subgraph EL[Equity and liabilities]
    E["Equity: share capital, retained earnings"]
    NCL["Non-current liabilities: long-term loans, bonds, leases"]
    CL["Current liabilities: payables, short-term debt, accruals"]
  end
  A === EL
```

The diagram shows the IFRS order. The two blocks always have the same total.

### Current and non-current classification

IAS 1 classifies an asset as current when it is cash, held for trading, or expected to be realized or used within the normal operating cycle or within 12 months. A liability is current when it is due within 12 months or the entity has no right to defer settlement beyond 12 months. Everything else is non-current. The operating cycle can exceed a year: whisky in a distillery stays a current asset while it ages for years.

The split matters because current assets minus current liabilities is [working capital](../corporate-finance/working-capital.md), the base of the [liquidity](../corporate-finance/liquidity.md) ratios. A loan whose covenant is breached at the reporting date usually becomes current, which can turn a healthy-looking balance sheet into a weak one overnight.

### Reading a balance sheet in five checks

1. **Does it balance, and is the total plausible?** Compare total assets with revenue and with last year.
2. **Short-term cover.** Current ratio and working capital: can current assets pay current liabilities?
3. **Quality of liquidity.** Quick ratio: cash and receivables only, without inventory.
4. **Leverage.** Interest-bearing debt to equity and total liabilities to equity (see [debt-to-equity ratio](../fundamental-analysis/debt-to-equity-ratio.md)).
5. **Quality of equity.** How much of equity is goodwill and other intangibles that could be written off in a bad year (*tangible equity* = equity minus goodwill and intangibles).

## Worked example

A company reports (in thousands): cash 120, receivables 340, inventory 260, property, plant and equipment 900, goodwill 180; payables 210, short-term debt 150, accrued expenses 60, long-term debt 500, lease liabilities 90; equity 790.

```python
# Python 3.12. Five checks on a simple balance sheet (thousands).
cash, receivables, inventory = 120, 340, 260
ppe, goodwill = 900, 180
payables, short_debt, accrued = 210, 150, 60
long_debt, leases = 500, 90
equity = 790
cur_a = cash + receivables + inventory
assets = cur_a + ppe + goodwill
cur_l = payables + short_debt + accrued
liabs = cur_l + long_debt + leases
print("1 balances:", assets, "=", liabs + equity, assets == liabs + equity)
print("2 current ratio:", round(cur_a / cur_l, 2), "working capital:", cur_a - cur_l)
print("3 quick ratio:", round((cash + receivables) / cur_l, 2))
debt = short_debt + long_debt + leases
print("4 debt / equity:", round(debt / equity, 2), "liabilities / equity:", round(liabs / equity, 2))
print("5 tangible equity:", equity - goodwill, "share of goodwill in equity:", f"{goodwill / equity:.0%}")
```

Output:

```text
1 balances: 1800 = 1800 True
2 current ratio: 1.71 working capital: 300
3 quick ratio: 1.1
4 debt / equity: 0.94 liabilities / equity: 1.28
5 tangible equity: 610 share of goodwill in equity: 23%
```

Reading: short-term cover is adequate (1.71, and 1.1 without inventory), debt is close to equity, and almost a quarter of equity is goodwill from past acquisitions. If that goodwill were impaired, debt to equity would rise from 0.94 to 740 / 610 = 1.21 without any cash leaving the company.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Composition of the balance sheet (thousands)"
  x-axis ["Current assets", "Non-current assets", "Current liabilities", "Non-current liabilities", "Equity"]
  y-axis "Amount" 0 --> 1200
  bar [720, 1080, 420, 590, 790]
```

The first two bars add up to 1,800, and so do the last three.

## Trade offs and when to use it

The balance sheet is the main source for judging solvency and liquidity, and lenders write covenants on it. Its limits: it is one date, and companies can make the year-end look better than the rest of the year (window dressing, such as delaying payments to suppliers); most items sit at historical cost; internally generated intangibles are missing. Read it together with the income statement and the cash flow statement, compare several year-ends, and read the notes on debt maturities and off-balance-sheet commitments.

## Common mistakes

- **Treating total assets as company value.** Use market value for value (see [market value and intrinsic value](../fundamental-analysis/market-value-and-intrinsic-value.md)).
- **Comparing balance sheets in different orders line by line.** Map IFRS and US GAAP layouts to the same categories first.
- **Ignoring the date.** A retailer's balance sheet in January (after the holiday season) looks very different from one in October.
- **Counting all current assets as cash.** Inventory and receivables must first be sold or collected.
- **Missing the debt reclassification.** A covenant breach can move long-term debt to current liabilities.

## Practice

1. Is a bank loan repayable in 14 months current or non-current at the reporting date? What can change the answer?
2. Current assets 500, of which inventory 200; current liabilities 400. Compute the current ratio, the quick ratio and working capital.
3. Why does a balance sheet always balance even when the company makes a loss?

### Answers

1. Non-current, unless a covenant is breached and the lender can demand repayment within 12 months, in which case it becomes current.
2. Current ratio 1.25, quick ratio 0.75, working capital 100.
3. Because equity is the residual: the loss reduces assets (or raises liabilities) and reduces equity by the same amount.

## Further reading

- IFRS Foundation. IAS 1 Presentation of Financial Statements. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-1-presentation-of-financial-statements/). Minimum line items and the current and non-current rules.
- IFRS Foundation (2024). IFRS 18 Presentation and Disclosure in Financial Statements. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements/). The standard that replaces IAS 1 from 2027.
- Ustawa o rachunkowości (Polish Accounting Act), Annex 1. [Link](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU19941210591). The prescribed Polish format of the bilans.
- Investopedia. Balance sheet: explanation, components and examples. [Link](https://www.investopedia.com/terms/b/balancesheet.asp). A short overview in US GAAP order.
- Brealey, R. A., Myers, S. C., Allen, F. et al. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Financial analysis built on the balance sheet.
