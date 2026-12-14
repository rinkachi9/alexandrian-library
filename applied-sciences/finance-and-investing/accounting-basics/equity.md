# Equity

## Summary

Equity is what belongs to the owners after every creditor has been paid: assets minus liabilities. On a company balance sheet it is called shareholders' equity and is made of the capital owners paid in, the profits kept in the business and a few adjustments. The same word also means an ownership stake (a share of stock), the part of a house that the owner has paid off, and a person's net worth. In every meaning equity is a residual claim, so it absorbs losses first and keeps all the gains above what is owed.

*This note is educational. It is not accounting, tax or investment advice.*

## Prerequisites

- [Accounting equation](accounting-equation.md): assets = liabilities + equity.
- [Assets](assets.md) and [liabilities](liabilities.md).

## Core concepts

### Definition

The IFRS Conceptual Framework (2018) defines *equity* as the residual interest in the assets of the entity after deducting all its liabilities. It is not measured on its own: it is whatever is left after assets and liabilities are measured.

```text
Equity = Assets - Liabilities
```

### Meanings of equity

| Context | What "equity" means | Example |
| --- | --- | --- |
| Company accounts | Shareholders' (stockholders') equity, the residual on the balance sheet | Equity of 905,000 in the worked example |
| Investing | An ownership stake, a share of stock; "equities" means stocks as an asset class | See [stocks](../financial-instruments/stocks.md) and [equity markets](../financial-markets/equity-markets.md) |
| Housing | Home equity: market value of the home minus the mortgage balance | House 400,000, mortgage 260,000, equity 140,000 |
| A person | Net worth: everything owned minus everything owed | See [personal financial statements](../personal-finance/personal-financial-statements.md) |
| Funding | Equity financing: raising money by selling ownership, not by borrowing | Contrast with [debt](../credit-and-debt/debt.md) |
| Asset class | Private equity: ownership of companies that are not listed | Not covered here |

### Analogy

Equity is the owner's share of a house bought with a mortgage. The bank's claim is fixed at the loan balance. The owner gets whatever the house is worth above that, which can grow without limit and can fall below zero. The analogy holds for every meaning above. It breaks for a company in one place: a shareholder of a limited company cannot lose more than the equity, while a homeowner with negative equity still owes the full mortgage.

### Components of shareholders' equity

| Component | Where it comes from |
| --- | --- |
| Share capital (common stock) | Nominal (par) value of the shares issued |
| Share premium (additional paid-in capital, APIC) | Amount received for new shares above nominal value |
| Retained earnings | Cumulative net income minus cumulative dividends |
| Treasury shares | Own shares bought back, shown as a deduction (see [share buybacks](../corporate-finance/share-buybacks.md)) |
| Accumulated other comprehensive income (OCI) | Gains and losses that bypass the income statement, such as currency translation of foreign subsidiaries or revaluation of some investments |
| Non-controlling interest (NCI) | In consolidated accounts, the share of subsidiaries owned by outside shareholders |

The first two are *contributed capital*: money owners put in. Retained earnings are *earned capital*: profit the business kept. In Polish accounts share capital is *kapitał zakładowy*, the share premium is booked in *kapitał zapasowy*, and earned capital appears as *zysk (strata) z lat ubiegłych* and *zysk (strata) netto* for the current year.

### Mechanism: how equity changes

Only five kinds of event change equity, and the statement of changes in equity (IAS 1) lists them line by line.

```mermaid
flowchart LR
  O[Opening equity] --> C[Closing equity]
  NI["+ net income or - loss"] --> C
  IS["+ shares issued"] --> C
  DV["- dividends"] --> C
  BB["- buybacks"] --> C
  OCI["+/- other comprehensive income"] --> C
```

The diagram shows every route into and out of equity. Borrowing, repaying a loan or buying a machine with cash do not change equity: they move amounts between assets and liabilities.

### Book value and market value of equity

The equity on the balance sheet is the *book value of equity*. The stock market prices the same claim as *market capitalization*: share price times shares outstanding. The two differ because the balance sheet records most assets at historical cost and leaves out internally built assets such as brands. How to use the ratio between them is explained in [book value and price-to-book](../fundamental-analysis/book-value-and-price-to-book.md).

### Negative equity

Equity is negative when liabilities exceed assets. For a company this follows from accumulated losses, or from buybacks and dividends larger than retained profit (some large US companies report negative equity for this reason while being profitable). Under Polish company law, when losses exceed the sum of supplementary and reserve capital plus half of the share capital, the management board must call a shareholders' meeting to decide whether the company continues (art. 233 KSH for a sp. z o.o.). For a homeowner, negative equity ("underwater") means the house would not pay off the mortgage if sold. Persistent negative equity is a sign of [financial distress](../corporate-finance/financial-distress.md).

## Worked example

A company starts the year with the equity below. During the year it earns 120,000, pays dividends of 40,000, issues 10,000 new shares with a nominal value of 1 at a price of 15, buys back own shares for 30,000 and records a currency translation loss of 5,000 in OCI.

```python
# Python 3.12. Roll-forward of shareholders' equity for one year.
opening = {"share capital": 100_000, "share premium": 400_000,
           "retained earnings": 250_000, "treasury shares": -50_000,
           "accumulated OCI": 10_000}
net_income, dividends = 120_000, -40_000
new_shares, par, issue_price = 10_000, 1, 15     # shares issued for cash
buyback = -30_000                                # own shares bought back
oci = -5_000                                     # e.g. translation loss on a foreign subsidiary
closing = dict(opening)
closing["share capital"] += new_shares * par
closing["share premium"] += new_shares * (issue_price - par)
closing["retained earnings"] += net_income + dividends
closing["treasury shares"] += buyback
closing["accumulated OCI"] += oci
for k in opening:
    print(f"{k:<18}{opening[k]:>10,}{closing[k]:>10,}")
print(f"{'total equity':<18}{sum(opening.values()):>10,}{sum(closing.values()):>10,}")
```

Output:

```text
share capital        100,000   110,000
share premium        400,000   540,000
retained earnings    250,000   330,000
treasury shares      -50,000   -80,000
accumulated OCI       10,000     5,000
total equity         710,000   905,000
```

Equity grew by 195,000: 150,000 from the share issue, 80,000 of retained profit, minus 30,000 of buybacks and 5,000 of OCI. Only 80,000 of the growth was earned. A reader who looks only at total equity would overstate how much the business generated.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Changes in equity during the year"
  x-axis ["Net income", "Shares issued", "Dividends", "Buyback", "OCI"]
  y-axis "Change" -50000 --> 160000
  bar [120000, 150000, -40000, -30000, -5000]
```

The leverage in home equity works the same way. With a house at 400,000 and a mortgage of 260,000, equity is 140,000. A 20% fall in the house price to 320,000 cuts equity to 60,000, a fall of 57%, because the whole loss lands on the owner.

## Trade offs and when to use it

Book equity is audited and objective, so lenders use it in covenants and regulators use it in capital rules for banks. It is a poor measure of what a company is worth: it ignores internally created intangibles and records most assets at old prices. It also mixes money owners put in with money the business earned, so read the components, not only the total. For a person, net worth is the single number that shows whether finances improve over the years.

## Common mistakes

- **Treating equity as cash.** Equity is a claim on all assets, not money in an account. A company with large equity can be short of cash (see [liquidity](../corporate-finance/liquidity.md)).
- **Reading growth in equity as profit.** New share issues raise equity without any earnings. Check the statement of changes in equity.
- **Ignoring treasury shares and OCI.** Both can move equity by large amounts without passing through net income.
- **Counting the whole house as wealth.** Only home equity is net worth, and it moves faster than the price because of the mortgage.
- **Taking negative equity as proof of insolvency.** After large buybacks a profitable company can have negative book equity and still pay its debts. Check cash flow and debt service.

## Practice

1. Assets 2.4 million, liabilities 1.9 million. What is equity, and who absorbs a 0.3 million write-down of assets?
2. A company issues 5,000 shares with a nominal value of 2 at a price of 20. How do share capital and share premium change?
3. Opening retained earnings 600, net income 90, dividends 50. What are closing retained earnings?
4. Why can equity rise in a year in which the company made a loss?

### Answers

1. 0.5 million. The owners: equity falls to 0.2 million, while liabilities stay the same.
2. Share capital rises by 10,000, share premium by 90,000.
3. 600 + 90 - 50 = 640.
4. Because new shares were issued or OCI was positive, and both raise equity without profit.

## Further reading

- IFRS Foundation (2018). Conceptual Framework for Financial Reporting. [Link](https://www.ifrs.org/issued-standards/list-of-standards/conceptual-framework/). The official definition of equity as a residual interest.
- IFRS Foundation. IAS 1 Presentation of Financial Statements. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-1-presentation-of-financial-statements/). Requires the statement of changes in equity and the components shown on the balance sheet.
- Investopedia. Shareholder equity (SE): definition and how to calculate it. [Link](https://www.investopedia.com/terms/s/shareholdersequity.asp). A short explanation of the formula and the components, with US terminology.
- Kodeks spółek handlowych (Polish Commercial Companies Code), art. 233. [Link](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU20000941037). The rule on losses that exceed half of the share capital in a limited liability company.
- Brealey, R. A., Myers, S. C., Allen, F. et al. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Equity financing, payout policy and the book and market value of equity.
