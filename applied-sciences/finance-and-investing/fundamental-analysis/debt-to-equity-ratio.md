# Debt-to-equity ratio

## Summary

The debt-to-equity ratio (D/E) compares what a company owes with what its owners have put in and left in the business. A D/E of 1 means creditors and shareholders fund the company equally. Higher D/E means more leverage: higher returns to shareholders in good years, larger losses and a higher risk of distress in bad ones. The ratio has several definitions (all liabilities or only interest-bearing debt, gross or net of cash, book or market equity), so any D/E figure must say which one it is.

*This note is educational. It is not investment advice.*

## Prerequisites

- [Liabilities](../accounting-basics/liabilities.md) and [equity](../accounting-basics/equity.md).
- [Debt](../credit-and-debt/debt.md), which explains leverage for households and firms.
- [Financial ratios](financial-ratios.md), where D/E appears in the overview table.

## Core concepts

### Definition

| Variant | Formula | Use |
| --- | --- | --- |
| Total liabilities to equity | Total liabilities / shareholders' equity | Broadest; includes payables, deferred revenue and provisions |
| Debt to equity | (Short-term debt + long-term debt + lease liabilities) / equity | The usual analyst version; counts only interest-bearing claims |
| Net debt to equity (gearing) | (Debt - cash and equivalents) / equity | Companies with large cash balances |
| Market D/E | Debt / market capitalization | Capital structure weights, as in [WACC](../corporate-finance/wacc.md) |

Related ratios measure the same thing on other scales. With L for liabilities, E for equity and A = L + E:

```text
Debt ratio        = L / A
Equity multiplier = A / E = 1 + L / E
```

A total-liabilities D/E of 1.5 is the same as a debt ratio of 60% and an equity multiplier of 2.5. The equity multiplier is the leverage factor in the DuPont split of [return on equity](return-on-equity.md).

### Analogy

D/E is the loan-to-own split on a house. A buyer who put down 20% and borrowed 80% has a D/E of 4. A 10% rise in the house price raises their own stake by 50%, and a 20% fall wipes it out. The analogy breaks because a company's lenders usually cannot seize the business on a price fall alone; trouble comes when cash flow cannot cover interest and principal or when a covenant is breached.

### Mechanism

**Leverage and risk.** Debt has fixed claims, so every unit of operating profit above the interest cost goes to shareholders, and every shortfall is theirs too. Rising D/E therefore raises the volatility of earnings per share, the cost of equity and, past some point, the cost of debt (see [WACC](../corporate-finance/wacc.md) and [financial distress](../corporate-finance/financial-distress.md)). D/E is a stock measure: it says how much is owed, not whether it can be served. Read it with a flow measure such as interest coverage (EBIT / interest) or net debt / EBITDA.

**Industry norms.** Utilities, telecoms and real estate companies have stable cash flows and collateral, and carry high D/E. Software and biotech companies have volatile or negative cash flows and few pledgeable assets, and carry little debt. Banks are a separate case: deposits are liabilities, so a bank's total-liabilities D/E is routinely around 10 and is assessed with regulatory capital ratios instead. Damodaran publishes D/E by industry each January; check the current figures there rather than relying on a fixed threshold.

**What changes the number without changing the business.**

- **Leases.** Since 2019 IFRS 16 (and ASC 842 in US GAAP) put most leases on the balance sheet as lease liabilities. Airlines and retailers that rented their planes and stores saw D/E jump overnight.
- **Buybacks.** A [share buyback](../corporate-finance/share-buybacks.md) reduces equity by the cash paid. Funded with new debt, it raises the numerator and lowers the denominator at once.
- **Negative equity.** After years of buybacks or losses, equity can turn negative and D/E becomes negative and meaningless. Switch to debt / EBITDA or debt / market capitalization.
- **Book versus market.** Book equity records history; market equity reflects expected profits. A firm with D/E of 3 on book and 0.3 on market has small book equity, not necessarily heavy debt.

```mermaid
flowchart TB
  DE[Debt-to-equity] --> N[Numerator choice]
  DE --> D[Denominator choice]
  N --> TL[All liabilities]
  N --> IB[Interest-bearing debt and leases]
  N --> ND[Net of cash]
  D --> BE[Book equity]
  D --> ME[Market capitalization]
  DE --> R[Read with coverage: EBIT / interest, net debt / EBITDA]
```

The diagram lists the choices that produce the different D/E figures, and the flow measures that should accompany any of them.

## Worked example

An invented company has total liabilities of 300 (interest-bearing debt 150, payables and other 150), cash 50, equity 200 and market capitalization 600, in millions. Step 2 adds 80 of leases under IFRS 16. Step 3 borrows 100 to buy back shares at the market price.

```python
# Python 3.12. Four versions of debt-to-equity for one invented company, before and after
# adopting lease accounting (IFRS 16) and after a debt-funded buyback. Millions.
def ratios(label, liabilities, debt, leases, cash, equity, mcap):
    print(f"{label:22} TL/E {liabilities / equity:4.2f}  D/E {(debt + leases) / equity:4.2f}  "
          f"netD/E {(debt + leases - cash) / equity:4.2f}  D/E market {(debt + leases) / mcap:4.2f}  "
          f"EM {(liabilities + equity) / equity:4.2f}")
# base: total liabilities 300 (debt 150, payables and other 150), cash 50, equity 200, market cap 600
ratios("Base", 300, 150, 0, 50, 200, 600)
# IFRS 16: 80 of operating leases come on balance sheet as lease liabilities (and right-of-use assets)
ratios("With leases (IFRS 16)", 380, 150, 80, 50, 200, 600)
# buyback of 100 funded by new debt: debt +100, equity -100; market cap falls by the cash paid
ratios("After buyback", 480, 250, 80, 50, 100, 500)
```

Output:

```text
Base                   TL/E 1.50  D/E 0.75  netD/E 0.50  D/E market 0.25  EM 2.50
With leases (IFRS 16)  TL/E 1.90  D/E 1.15  netD/E 0.90  D/E market 0.38  EM 2.90
After buyback          TL/E 4.80  D/E 3.30  netD/E 2.80  D/E market 0.66  EM 5.80
```

The same company reports D/E anywhere from 0.25 to 1.50 before anything happens, depending on the definition. The lease change raises interest-bearing D/E by half with no new borrowing. The buyback more than doubles the equity multiplier, which will also inflate ROE.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Interest-bearing D/E in the three steps"
  x-axis ["Base", "With leases", "After buyback"]
  y-axis "Debt to book equity" 0 --> 4
  bar [0.75, 1.15, 3.3]
```

## Trade offs and when to use it

D/E is simple and available for every company, and it is the first screen for balance sheet risk. It ignores maturity (debt due next year versus in 20 years), interest rates, covenants and the cash flow to serve the debt, and it is distorted by small or negative book equity. Use it within one industry, over several years, and together with interest coverage and net debt / EBITDA.

## Common mistakes

- **Not stating the definition.** Total liabilities to equity and debt to equity differ by a factor of two in the example.
- **Comparing across industries.** A D/E of 2 is normal for a utility and alarming for a software company.
- **Forgetting leases.** Pre-2019 figures and post-2019 figures are not comparable for lease-heavy companies.
- **Reading low D/E as low risk** when cash flows are volatile or the debt matures soon.
- **Taking a negative D/E as "no debt".** It means negative equity.

## Practice

1. Debt 400, leases 100, cash 150, equity 250. What are D/E and net D/E?
2. A company's debt ratio (L / A) is 75%. What are its total-liabilities D/E and its equity multiplier?
3. Why did many airlines report higher D/E in 2019 without borrowing more?
4. Book D/E is 4.0 and market D/E is 0.4. What is the most likely explanation?

### Answers

1. D/E = 500 / 250 = 2.0; net D/E = 350 / 250 = 1.4.
2. L / E = 0.75 / 0.25 = 3.0, and the equity multiplier is 4.0.
3. IFRS 16 and ASC 842 brought their aircraft and other leases onto the balance sheet as lease liabilities.
4. Book equity is small relative to the market value, for example after large buybacks or because intangibles are not recorded; the market sees ample equity cushion.

## Further reading

- Investopedia. Debt-to-Equity (D/E) Ratio. [Link](https://www.investopedia.com/terms/d/debtequityratio.asp). Formula, variants and interpretation.
- Damodaran, A. Damodaran Online: debt ratios and fundamentals by industry. [Link](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datacurrent.html). Annual industry data on book and market D/E.
- IFRS Foundation. IFRS 16 Leases. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-16-leases/). The standard that brought leases onto the balance sheet from 2019.
- Brealey, R. A., Myers, S. C., Allen, F. et al. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Capital structure, leverage and financial distress.
