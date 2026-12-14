# Liquidity

## Summary

Liquidity is the ability to get cash when it is needed without losing much value. The word has three related uses. An asset is liquid if it can be sold quickly near its fair price. A company or household is liquid if its liquid assets cover the bills coming due. A market is liquid if large trades go through at a narrow spread without moving the price. Liquidity is not the same as solvency: a business can own more than it owes and still fail because the cash arrives too late.

*This note is educational. It is not investment or accounting advice.*

## Prerequisites

- [Working capital](working-capital.md).
- [Assets](../accounting-basics/assets.md).

## Core concepts

### Definition

- A **liquid asset** is an asset that can be converted into cash quickly, at low cost and close to its market value. Cash is liquid by definition. Treasury bills, money market funds and large listed shares are close behind. Real estate, private company stakes and specialized machinery are illiquid.
- **Accounting liquidity** is the ability of an entity to meet its short-term obligations from its current assets.
- **Market liquidity** is the ease of trading an asset in a market without moving its price.
- **Funding liquidity** is the ability to borrow or roll over debt when needed.

### Analogy

The board game Monopoly is a short course in liquidity. A player who buys every property and builds hotels can still lose the game on one unlucky roll: the rent is due now, the cash is gone, and the only way to raise it is to mortgage properties to the bank for half their printed price or sell houses back at half what they cost. That forced discount is a fire-sale haircut. A player with fewer properties and a cash reserve survives the same roll. The analogy breaks in two places. Real assets have no fixed mortgage value set by the rules, since the discount depends on who is buying and how fast. And real firms can borrow from many lenders, sell receivables or negotiate with creditors, which the game does not allow.

### Ranking of assets by liquidity

The flowchart orders common assets from the most to the least liquid. The further right, the longer the sale takes and the larger the discount in a hurry.

```mermaid
flowchart LR
  C[Cash and deposits] --> T[Treasury bills, money market funds]
  T --> S[Listed large-cap shares, government bonds]
  S --> R[Receivables]
  R --> I[Inventory]
  I --> E[Equipment]
  E --> P[Real estate, private stakes]
```

A *haircut* is the percentage cut from the market value of an asset when it is sold quickly or pledged as collateral. Lenders apply haircuts in repo and margin lending for the same reason: the price at which they could sell in a hurry is lower than the last quoted price.

### Accounting liquidity ratios

The current ratio and the quick ratio are defined in [financial ratios](../fundamental-analysis/financial-ratios.md). The strictest test is the cash ratio:

```text
Cash ratio = (cash + cash equivalents + marketable securities) / current liabilities
```

It asks whether the company could pay all current liabilities today without collecting receivables or selling stock. Values well below 1 are normal for healthy companies, because receivables and operating cash flow cover the rest. The ratios are snapshots. A better test for a lender is a 13-week cash flow forecast: cash at the start, receipts and payments week by week, and the lowest point.

### Market liquidity

In a market, liquidity shows in three dimensions: the *bid-ask spread* (the cost of an immediate round trip), the *depth* (how much can trade at the best prices) and *resilience* (how fast prices recover after a large trade). See [order types and the order book](../financial-markets/order-types-and-order-book.md). Market liquidity can vanish exactly when it is most needed, as in March 2020, when even US Treasury markets showed strain.

### Liquidity versus solvency

*Solvency* is the ability to meet all obligations over the long run: assets exceed liabilities and the business earns enough to service its debt. Liquidity is about timing. A solvent but illiquid company can be pushed into default by a creditor who will not wait, which is how many otherwise viable firms enter [financial distress](financial-distress.md). An insolvent company can be liquid for a while by borrowing, which only delays the problem. The [debt-to-equity ratio](../fundamental-analysis/debt-to-equity-ratio.md) is a solvency measure, and the cash ratio is a liquidity measure.

### Personal liquidity

For a household the liquid reserve is the [emergency fund](../personal-finance/emergency-fund.md). Home equity and retirement accounts are part of net worth but not of liquidity: selling a flat takes months, and early withdrawals from retirement accounts often carry tax penalties.

## Worked example

A company has current liabilities of 300. Its assets are listed with an assumed haircut for a sale within 30 days. The haircuts are invented for the example.

```python
# Python 3.12. Liquidity ratios and the cash raised in a forced sale.
cash, securities, receivables, inventory, prepaid = 40, 60, 150, 250, 20
current_liab = 300
current = cash + securities + receivables + inventory + prepaid
print(f"current ratio {current / current_liab:.2f}")
print(f"quick ratio   {(cash + securities + receivables) / current_liab:.2f}")
print(f"cash ratio    {(cash + securities) / current_liab:.2f}")
# Book value and the share recoverable within 30 days (assumed haircuts).
assets = {"cash": (40, 0.00), "securities": (60, 0.05), "receivables": (150, 0.20),
          "inventory": (250, 0.50), "building": (400, 0.40)}
total = 0
for k, (book, haircut) in assets.items():
    got = book * (1 - haircut)
    total += got
    print(f"{k:12} book {book:4} haircut {haircut:4.0%} cash {got:6.1f}")
print("raised", total, "of book", sum(b for b, _ in assets.values()))
```

Output:

```text
current ratio 1.73
quick ratio   0.83
cash ratio    0.33
cash         book   40 haircut   0% cash   40.0
securities   book   60 haircut   5% cash   57.0
receivables  book  150 haircut  20% cash  120.0
inventory    book  250 haircut  50% cash  125.0
building     book  400 haircut  40% cash  240.0
raised 582.0 of book 900
```

The current ratio of 1.73 looks comfortable, but only a third of the current liabilities is covered by cash and securities, and a forced sale of everything raises 582 against a book value of 900. The chart shows book value against cash raised.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d"
---
xychart-beta
  title "Book value and cash from a 30-day sale (bars: book, cash)"
  x-axis ["Cash", "Securities", "Receivables", "Inventory", "Building"]
  y-axis "Amount" 0 --> 450
  bar [40, 60, 150, 250, 400]
  bar [40, 57, 120, 125, 240]
```

## Trade offs and when to use it

Liquidity costs return: cash and Treasury bills earn less than the business or than equities. Too little invites a crisis on one bad month, too much is idle capital. Firms set a minimum cash buffer, keep an undrawn credit line (a committed facility costs a commitment fee but provides cash when markets close) and match the maturity of debt to the life of the assets they finance. Investors accept lower returns on liquid assets and demand an *illiquidity premium* on assets they cannot sell quickly.

## Common mistakes

- **Treating the current ratio as a liquidity test.** Inventory and receivables may not turn into cash in time. Use the cash ratio and a cash forecast.
- **Using the last traded price for an illiquid asset.** Apply a realistic haircut.
- **Funding long-term assets with short-term debt.** A loan that must be rolled over every year creates a liquidity risk even for a sound business.
- **Counting a credit line that the bank can cancel.** Check whether the facility is committed and what covenants apply.

## Practice

1. Cash 30, marketable securities 20, current liabilities 200. What is the cash ratio, and is a value this low necessarily a problem?
2. Explain the difference between being illiquid and being insolvent with one example of each.
3. Why do lenders apply larger haircuts to equities than to government bonds?

### Answers

1. 0.25. Not necessarily: receivables and operating cash flow may cover the rest, and a cash forecast settles the question.
2. Illiquid: a profitable builder with unsold flats cannot pay a loan due this month. Insolvent: a firm whose liabilities exceed the value of its assets and whose earnings cannot cover its debt.
3. Equity prices are more volatile and markets in a stress can thin out, so the value at which the lender could sell in a hurry is less certain.

## Further reading

- Investopedia. Liquidity. [Link](https://www.investopedia.com/terms/l/liquidity.asp). Definitions of market and accounting liquidity.
- Investopedia. Liquid asset. [Link](https://www.investopedia.com/terms/l/liquidasset.asp). Examples of liquid assets and how they are ranked.
- Investopedia. Lessons Monopoly teaches. [Link](https://www.investopedia.com/articles/basics/12/lessons-monopoly-teaches.asp). Money lessons from the game, used here for the liquidity analogy.
- Brunnermeier, M. K., Pedersen, L. H. (2009). Market liquidity and funding liquidity. Review of Financial Studies, 22(6), 2201-2238. [DOI](https://doi.org/10.1093/rfs/hhn098). How market and funding liquidity reinforce each other in a crisis.
- Brealey, R. A., Myers, S. C., Allen, F. et al. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Short-term financing and cash management.
