# Financial distress

## Summary

Financial distress is the state of a company (or a person) that has trouble meeting its obligations to creditors. It usually starts as a liquidity problem, can turn into insolvency and may end in bankruptcy, or in a restructuring that keeps the business alive. Distress is costly even if the company survives: lawyers' fees, lost customers and suppliers, and good projects passed over all reduce value. Creditors are paid in a strict order of priority, so shareholders usually lose the most. Early warning measures such as the Altman Z-score combine a few ratios to flag the risk.

*This note is educational. It is not legal, investment or accounting advice.*

## Prerequisites

- [Liquidity](liquidity.md).
- [Debt](../credit-and-debt/debt.md) and [liabilities](../accounting-basics/liabilities.md).

## Core concepts

### Definition

- **Financial distress:** a firm's operating cash flow is not enough to pay its current obligations, such as interest, principal or trade payables, and it must take corrective action.
- **Insolvency:** the legal condition of not being able to pay. Two tests are common. The *cash-flow test*: the debtor cannot pay its debts as they fall due. The *balance-sheet test*: liabilities exceed the value of assets.
- **Bankruptcy:** a court procedure that deals with an insolvent debtor, either by reorganizing it or by liquidating it and distributing the proceeds to creditors.
- A **creditor** is a party that is owed money: a bank or bondholder (financial creditor), a supplier (trade creditor), an employee owed wages, or a tax authority.

Financial distress is different from *economic distress*. An economically distressed firm has a business that does not earn its keep. A financially distressed firm may have a sound business and simply too much debt for it.

### Analogy

Distress is like a fever. It is a symptom with many causes, it is uncomfortable but survivable if treated early, and a high fever left alone damages organs that were healthy. The analogy breaks because a fever does not change who controls the patient, while distress shifts control from shareholders toward creditors.

### Mechanism: from distress to resolution

The flowchart shows the usual path and the exits.

```mermaid
flowchart LR
  S[Shock or too much debt] --> L[Liquidity squeeze]
  L --> B[Covenant breach, missed payment]
  B --> O[Out-of-court workout]
  B --> C[Court procedure]
  O --> R[Restructured firm]
  C --> RE[Reorganization]
  C --> LQ[Liquidation]
  RE --> R
```

**Warning signs:** falling or negative operating cash flow, covenant breaches or waivers, stretched payables (days payables outstanding rising, see [working capital](working-capital.md)), a credit line fully drawn, auditor's going-concern doubt, credit rating downgrades, departure of the chief financial officer, bond prices well below par.

### Costs of distress

- **Direct costs:** legal, advisory and court fees.
- **Indirect costs:** customers leave because they fear for warranties and supply, suppliers demand cash on delivery, key staff quit, management time goes to creditors, and the firm passes up profitable projects because the gains would go to creditors (*debt overhang*, Myers 1977).

Andrade and Kaplan (1998) studied 31 highly leveraged transactions of the 1980s that later became distressed and estimated the costs of financial distress at 10 to 20 percent of firm value. These costs are the reason that [WACC](wacc.md) rises at high debt levels and that the tax benefit of debt has a limit.

### Priority of claims

When assets are distributed in liquidation, the *absolute priority rule* says each class is paid in full before the next class gets anything. In simplified order:

| Rank | Claim | Typical recovery |
| --- | --- | --- |
| 1 | Costs of the procedure, some employee and tax claims (by law) | High |
| 2 | Secured creditors, up to the value of their collateral | High |
| 3 | Senior unsecured creditors (bonds, trade creditors) | Partial |
| 4 | Subordinated (junior) debt | Low |
| 5 | Preferred and then common shareholders ([equity](../accounting-basics/equity.md)) | Usually zero |

The exact order of statutory claims differs by country. In reorganizations, deviations from absolute priority are common because junior parties can delay the plan.

### Altman Z-score

Altman (1968) used discriminant analysis on 66 US manufacturers, half of which had gone bankrupt, to combine five ratios:

```text
Z = 1.2 X1 + 1.4 X2 + 3.3 X3 + 0.6 X4 + 1.0 X5
X1 = working capital / total assets
X2 = retained earnings / total assets
X3 = EBIT / total assets
X4 = market value of equity / total liabilities
X5 = sales / total assets
```

Zones: Z above 2.99 is "safe", 1.81 to 2.99 is a grey zone, below 1.81 is "distress". Later versions exist for private firms (Z', book equity in X4) and for non-manufacturers (Z'', without X5).

## Worked example

A listed manufacturer in two consecutive years. All figures are invented.

```python
# Python 3.12. Altman (1968) Z-score for a listed manufacturer, two years.
def z(wc, re, ebit, mve, sales, ta, tl):
    x = [wc / ta, re / ta, ebit / ta, mve / tl, sales / ta]
    w = [1.2, 1.4, 3.3, 0.6, 1.0]
    return x, sum(a * b for a, b in zip(w, x))

def zone(s):
    return "safe" if s > 2.99 else ("distress" if s < 1.81 else "grey")

years = {
    "year 1": dict(wc=250, re=400, ebit=180, mve=1200, sales=1500, ta=1000, tl=500),
    "year 2": dict(wc=20, re=250, ebit=10, mve=300, sales=1100, ta=1000, tl=750),
}
for y, d in years.items():
    x, s = z(**d)
    print(y, "X1..X5", [round(v, 3) for v in x], "Z", round(s, 2), zone(s))
```

Output:

```text
year 1 X1..X5 [0.25, 0.4, 0.18, 2.4, 1.5] Z 4.39 safe
year 2 X1..X5 [0.02, 0.25, 0.01, 0.4, 1.1] Z 1.75 distress
```

Working capital nearly disappeared, operating profit collapsed, the share price fell and borrowing rose. The market value term (X4) drives most of the drop, from 1.44 to 0.24 after weighting. The chart compares the weighted contributions.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d"
---
xychart-beta
  title "Weighted Z-score components (bars: year 1, year 2)"
  x-axis ["1.2 X1", "1.4 X2", "3.3 X3", "0.6 X4", "1.0 X5"]
  y-axis "Contribution" 0 --> 1.6
  bar [0.30, 0.56, 0.594, 1.44, 1.5]
  bar [0.024, 0.35, 0.033, 0.24, 1.1]
```

## Trade offs and when to use it

Ways out of distress, from the mildest:

- **Operational fixes:** cut costs, sell non-core assets, collect receivables, stop dividends and [buybacks](share-buybacks.md).
- **Out-of-court workout:** extend maturities, waive covenants, swap debt for equity. Cheaper and faster than court, but needs nearly all creditors to agree.
- **Court reorganization:** in the US, Chapter 11 keeps the firm running under court protection while a plan is voted by creditor classes. In Poland the equivalent is a restructuring procedure (*postepowanie restrukturyzacyjne*) under the Restructuring Law of 2015.
- **Liquidation:** in the US Chapter 7, in Poland bankruptcy (*upadlosc*) under the Bankruptcy Law of 2003. The firm is sold off and creditors are paid by priority.

The Z-score is quick and uses public data. It was fitted on 1946 to 1965 US manufacturers, so its coefficients do not transfer cleanly to banks, service firms or other countries. Treat it as a screen, not a forecast.

## Common mistakes

- **Equating distress with a bad business.** Many distressed firms are viable with less debt. Separate the operating problem from the capital structure problem.
- **Waiting too long.** Options shrink as cash runs out. Directors in many jurisdictions, Poland among them, are personally liable for filing for bankruptcy late.
- **Assuming shareholders recover something.** Equity is last in line and is often wiped out in a reorganization.
- **Using the Z-score for a bank or a startup.** The model was not built for them.

## Practice

1. A firm's assets are worth more than its liabilities, but it cannot pay a bond due next week. Which insolvency test does it fail?
2. Why might managers of a distressed firm refuse a project with a positive NPV?
3. Liquidation raises 500. Secured debt is 300, unsecured debt 400, equity book value 200. How much do unsecured creditors recover per unit of claim?

### Answers

1. The cash-flow test. It passes the balance-sheet test.
2. Debt overhang: most of the project's value would go to creditors, while shareholders would fund it.
3. Secured creditors take 300, 200 is left for 400 of unsecured claims: 0.50 per unit. Shareholders get nothing.

## Further reading

- Altman, E. I. (1968). Financial ratios, discriminant analysis and the prediction of corporate bankruptcy. Journal of Finance, 23(4), 589-609. [DOI](https://doi.org/10.1111/j.1540-6261.1968.tb00843.x). The original Z-score.
- Andrade, G., Kaplan, S. N. (1998). How costly is financial (not economic) distress? Evidence from highly leveraged transactions that became distressed. Journal of Finance, 53(5), 1443-1493. [NBER working paper](https://www.nber.org/papers/w6145). The 10 to 20 percent estimate.
- Myers, S. C. (1977). Determinants of corporate borrowing. Journal of Financial Economics, 5(2), 147-175. [DOI](https://doi.org/10.1016/0304-405X(77)90015-0). The debt overhang problem.
- Investopedia. Financial distress. [Link](https://www.investopedia.com/terms/f/financial_distress.asp). Overview of signs and consequences.
- Investopedia. Creditor. [Link](https://www.investopedia.com/terms/c/creditor.asp). Types of creditors and their rights.
