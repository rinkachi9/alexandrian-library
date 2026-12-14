# Budget balance: surplus, deficit and balanced budget

## Summary

The budget balance is revenue minus spending over a period, usually a year. When it is positive the budget is in surplus, when it is negative it is in deficit, and when it is zero the budget is balanced. For a government the balance is usually stated as a share of gross domestic product (GDP). A deficit is a flow that adds to public debt, which is a stock, and whether a given debt level is sustainable depends on the interest rate, the growth rate and the balance excluding interest.

## Prerequisites

- [Gross domestic product](gross-domestic-product.md), because balances and debt are compared with GDP.
- The household version of the same idea, a monthly plan of income and spending, is in [budgeting](../../../applied-sciences/finance-and-investing/personal-finance/budgeting.md). Debt as a tool for a household or company is in [debt](../../../applied-sciences/finance-and-investing/credit-and-debt/debt.md).

## Core concepts

### Definition

```text
budget balance = revenue - expenditure
balance > 0: surplus      balance = 0: balanced budget      balance < 0: deficit
```

- *Revenue* for a government is mainly taxes and social contributions, plus fees, dividends from state companies and transfers such as EU funds.
- *Expenditure* includes wages of public employees, purchases, social transfers, investment and interest on public debt.
- The *general government* balance covers central government, local government and social security funds together. This is the figure used in EU statistics.

The same three words apply to a household or a company: a household that spends less than it earns runs a surplus. The difference is that a government with its own currency can borrow in that currency on a scale and for a time that no household can.

### Analogy

A bathtub. The water level is public debt. The tap is borrowing to cover deficits, and the drain is repayment from surpluses. A deficit raises the level, a surplus lowers it, a balanced budget keeps it where it is. The analogy breaks because the size of the tub also grows: if GDP grows faster than debt, the debt ratio falls even while the tap is running.

### Deficit and debt

The *deficit* is a flow over a year. The *debt* is the stock accumulated by past deficits minus past surpluses (plus some financial transactions). A country can cut its deficit and still see its debt rise, as long as the deficit stays above zero.

### Primary and overall balance

The *overall balance* includes interest payments. The *primary balance* excludes them:

```text
primary balance = overall balance + interest payments
```

The primary balance shows whether current policy covers current spending. A country with a large inherited debt can run a primary surplus and an overall deficit at the same time.

### Cyclical and structural balance

Tax revenue falls and unemployment benefits rise in a recession without any change in law. These *automatic stabilizers* move the balance with the business cycle. The *cyclically adjusted balance* estimates what the balance would be if the economy were at its potential output. The *structural balance* also removes one-off measures. Both depend on an estimate of potential output that cannot be observed, so they are revised often and different institutions publish different numbers.

### How deficits are financed

A government finances a deficit mainly by issuing bonds (treasury bills and longer bonds sold at auction), by borrowing from international lenders, or by drawing down cash reserves. Direct financing by the central bank is forbidden in the EU by Article 123 of the Treaty on the Functioning of the European Union (TFEU), because it risks inflation.

### Debt dynamics

With the debt ratio d (debt / GDP), the nominal interest rate r on debt, nominal GDP growth g and the primary balance pb as a share of GDP:

```text
d(t) = d(t-1) x (1 + r) / (1 + g) - pb(t)
```

If r is below g, debt shrinks relative to GDP even with a small primary deficit. If r is above g, the country needs a primary surplus just to keep the ratio stable. The stabilizing primary balance is d x (r - g) / (1 + g).

```mermaid
flowchart LR
  PB[Primary balance] --> OB[Overall balance]
  INT[Interest on debt] --> OB
  OB -->|deficit adds, surplus subtracts| D[Debt stock]
  D --> R[Debt to GDP ratio]
  G[Nominal GDP growth] --> R
  D --> INT
```

The diagram shows the loop that makes debt self-reinforcing: debt creates interest, interest enlarges the deficit, the deficit adds to debt. Growth is the only force on the right that shrinks the ratio without a surplus.

### EU fiscal rules

The Treaty sets two reference values (Protocol 12 to the TFEU): a general government deficit of 3% of GDP and gross debt of 60% of GDP. A country that breaches them can be placed under the *excessive deficit procedure* (Article 126 TFEU), which sets a deadline to correct the deficit and can end in fines. The 2024 reform of the economic governance framework kept both reference values and replaced the structural balance targets with a multi-year path for net government expenditure agreed with each country.

### Balanced budget rules

Some governments bind themselves to balance by law: most US states must balance their operating budgets, Germany limits the structural federal deficit to 0.35% of GDP under its debt brake (Schuldenbremse, amended in 2025 to exempt part of defense spending), and Poland's constitution caps public debt at three fifths of GDP (Article 216). The argument for such rules is that they stop a bias towards deficits. The argument against is that a strict annual balance forces spending cuts in a recession, which deepens it.

The *balanced budget multiplier* (Haavelmo, 1945) says that in a simple Keynesian model an increase in spending financed by an equal increase in taxes raises output by the same amount, a multiplier of one. This is a textbook result. Empirical estimates of fiscal multipliers vary widely by country, period and the state of the economy, so treat the value of one as a model property, not a measured fact.

## Worked example

Three countries start with debt of 60% of GDP. The script runs the debt dynamics equation for ten years.

```python
# Python 3.12. Debt dynamics: debt ratio next year = d * (1 + r) / (1 + g) - primary balance.
def path(d0, r, g, pb, years=10):
    d, out = d0, [d0]
    for _ in range(years):
        d = d * (1 + r) / (1 + g) - pb
        out.append(d)
    return out
cases = {"r=3% g=4% pb=-1%": (0.03, 0.04, -0.01), "r=5% g=2% pb=-1%": (0.05, 0.02, -0.01), "r=5% g=2% pb=+1.5%": (0.05, 0.02, 0.015)}
for name, (r, g, pb) in cases.items():
    p = path(0.60, r, g, pb)
    print(f"{name:20s}", " ".join(f"{x:.1%}" for x in p[::2]))
# primary balance that keeps the ratio at 60% when r=5%, g=2%
print("stabilizing primary balance:", f"{0.60 * (0.05 - 0.02) / 1.02:.2%}")
```

Output (years 0, 2, 4, 6, 8, 10):

```text
r=3% g=4% pb=-1%     60.0% 60.8% 61.7% 62.5% 63.3% 64.1%
r=5% g=2% pb=-1%     60.0% 65.6% 71.6% 77.9% 84.5% 91.6%
r=5% g=2% pb=+1.5%   60.0% 60.5% 61.1% 61.7% 62.3% 63.0%
```

```text
stabilizing primary balance: 1.76%
```

The same primary deficit of 1% raises debt by 4 points in ten years when growth exceeds the interest rate, and by more than 30 points when it does not. The third country runs a primary surplus of 1.5% and its debt still drifts up, because it needs 1.76% to hold the ratio. The inputs are invented for illustration.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Debt to GDP over ten years (%)"
  x-axis ["Y0", "Y2", "Y4", "Y6", "Y8", "Y10"]
  y-axis "Debt (% of GDP)" 55 --> 95
  line [60.0, 60.8, 61.7, 62.5, 63.3, 64.1]
  line [60.0, 65.6, 71.6, 77.9, 84.5, 91.6]
  line [60.0, 60.5, 61.1, 61.7, 62.3, 63.0]
```

The blue line is the first country (r below g), the red line the second (r above g, primary deficit) and the green line the third (r above g, primary surplus).

## Trade offs and when to use it

The mainstream Keynesian view, which is widely held but not unanimous, is that deficits are appropriate in a recession, when automatic stabilizers and temporary measures support demand, and surpluses are appropriate in a boom, so that debt falls over the cycle. Deficits that finance investment with a return above the interest rate can be justified like productive debt for a company. The costs of persistent deficits are higher interest bills, less room to respond to the next crisis and, at the extreme, a loss of market access. The debated points are how large fiscal multipliers are, whether a debt threshold exists above which growth slows (the 90% threshold of Reinhart and Rogoff, 2010, was weakened by a data error found by Herndon, Ash and Pollin, 2014), and how far r below g can be relied on.

## Common mistakes

- **Confusing deficit with debt.** A falling deficit still adds to debt.
- **Comparing amounts without GDP.** A deficit of 50 billion is large for one country and small for another.
- **Reading a cyclical deficit as a policy choice.** Check the cyclically adjusted figure before judging policy.
- **Treating a government like a household.** A household cannot issue the currency it owes, and it does not live forever. A government that borrows in a foreign currency is closer to the household case.

## Practice

1. A government collects 400 and spends 430, of which 25 is interest. What are the overall and primary balances?
2. Debt is 80% of GDP, r = 4%, g = 3%. What primary balance keeps the ratio stable?
3. Why can a country with a primary surplus see its debt ratio rise?

### Answers

1. Overall balance -30 (a deficit). Primary balance -30 + 25 = -5.
2. 0.80 × 0.01 / 1.03 ≈ 0.78% of GDP.
3. Because interest above growth raises the ratio faster than the surplus lowers it.

## Further reading

- Investopedia. Budget Surplus; Budget Deficit; Balanced Budget. [Surplus](https://www.investopedia.com/terms/b/budget-surplus.asp), [deficit](https://www.investopedia.com/terms/b/budget-deficit.asp), [balanced](https://www.investopedia.com/terms/b/balanced-budget.asp). Short definitions of the three states.
- European Union. Treaty on the Functioning of the European Union, Articles 123 and 126 and Protocol 12 on the excessive deficit procedure. [Link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:12016E/TXT). The legal source of the 3% and 60% reference values.
- European Commission. Economic governance review. [Link](https://economy-finance.ec.europa.eu/economic-and-fiscal-governance/economic-governance-review_en). The 2024 reform of EU fiscal rules.
- Haavelmo, T. (1945). Multiplier effects of a balanced budget. Econometrica, 13(4), 311-318. The original balanced budget multiplier.
- Blanchard, O. (2019). Public debt and low interest rates. American Economic Review, 109(4), 1197-1229. [DOI](https://doi.org/10.1257/aer.109.4.1197). The role of r minus g in debt sustainability.
- Herndon, T., Ash, M. and Pollin, R. (2014). Does high public debt consistently stifle economic growth? A critique of Reinhart and Rogoff. Cambridge Journal of Economics, 38(2), 257-279. [DOI](https://doi.org/10.1093/cje/bet075). The correction of the 90% threshold result.
