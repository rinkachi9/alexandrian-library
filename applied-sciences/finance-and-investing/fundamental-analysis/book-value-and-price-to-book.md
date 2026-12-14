# Book value and price-to-book

## Summary

Book value is what the accounts say something is worth: for one asset, its cost less accumulated depreciation and impairment, and for a company, its shareholders' equity (assets minus liabilities). Book value per share (BVPS) divides the equity that belongs to common shareholders by the shares outstanding. The price-to-book ratio (P/B) compares the market price with BVPS. P/B is informative for banks, insurers and asset-heavy firms whose balance sheets carry most of their value, and close to useless for companies whose value sits in brands, software and people that accounting does not record.

*This note is educational. It is not investment advice.*

## Prerequisites

- [Equity](../accounting-basics/equity.md) and the [balance sheet](../accounting-basics/balance-sheet.md).
- [Market value and intrinsic value](market-value-and-intrinsic-value.md), which places book value among the other meanings of value.
- [Financial ratios](financial-ratios.md), where P/B appears in the overview table.

## Core concepts

### Definition

- **Book value of an asset:** historical cost minus accumulated depreciation, amortization and impairment. A machine bought for 100 and depreciated by 10 a year has a book value of 70 after three years, whatever it would fetch if sold.
- **Book value of a company:** total assets minus total liabilities, which equals total shareholders' equity on the [balance sheet](../accounting-basics/balance-sheet.md).
- **Book value per share (BVPS):**

```text
BVPS = (total equity - preferred equity - non-controlling interests) / common shares outstanding
```

Use the shares outstanding at the balance sheet date, not the weighted average used for EPS, because BVPS measures a stock at a date and EPS measures a flow over a period (see [outstanding shares](../financial-instruments/outstanding-shares.md)).

- **Tangible book value:** common equity minus goodwill and other intangible assets. It answers what would be left if the intangibles turned out to be worth nothing, and it is the usual measure for banks.
- **Price-to-book (P/B):** share price / BVPS, or market capitalization / common equity. Price-to-tangible-book (P/TB) uses tangible book value.

### Analogy

Book value is the purchase receipts in a drawer, minus wear. The market price is what a buyer offers for the whole house today. For a house of bricks the two stay close. For a house whose value is a famous view or a business run from it, the receipts say little. The analogy breaks because a company's receipts also include liabilities, so book value can be negative while the business is still valuable.

### Mechanism

P/B, ROE and P/E are tied by an identity. Multiplying and dividing price by earnings:

```text
P/B = P / BVPS = (EPS / BVPS) x (P / EPS) = ROE x P/E
```

ROE here uses year-end common equity, so the identity is exact only with matching denominators. A high P/B is therefore either a high ROE, a high P/E, or both. A company earning 40% on equity deserves a much higher P/B than one earning 8%, and comparing P/B without ROE is comparing half the picture. In valuation terms, a company whose ROE equals its [cost of equity](../corporate-finance/wacc.md) should trade near book value, and P/B above 1 is the market paying for expected returns above that [hurdle rate](../corporate-finance/hurdle-rate.md).

```mermaid
flowchart LR
  BS[Balance sheet] --> E[Common equity]
  E --> BV[BVPS]
  E --> TB[Tangible BVPS]
  P[Share price] --> PB[P/B]
  BV --> PB
  PB --> ID["P/B = ROE x P/E"]
  ROE[Return on equity] --> ID
  PE[P/E] --> ID
```

The diagram shows where the inputs come from and how P/B decomposes into profitability (ROE) and the earnings multiple (P/E).

**When P/B is useful.** Banks and insurers hold mostly financial assets carried at or near fair value, and regulators measure their capital from book equity, so book value is close to economic value and P/TB is a standard yardstick. Asset-heavy firms (utilities, steel, shipping, real estate) also have balance sheets that describe most of the business.

**When it is not.** Internally developed intangibles (research, software, brands, customer lists) are mostly expensed, not capitalized, under IAS 38 and US GAAP, so software and consumer brand companies show small book values and very high P/B. Large [share buybacks](../corporate-finance/share-buybacks.md) reduce equity by the cash paid; several large US companies have negative equity after years of buybacks, which makes P/B meaningless (a negative or huge number). Acquisitions add goodwill, which inflates book value with a figure that only reflects a past purchase price.

**P/B below 1.** The market values the equity below the accounts. Possible readings, from benign to bad: the stock is cheap (the value investor's thesis), the assets are overstated and write-downs are coming, the ROE is below the cost of equity so every unit of book value is worth less than one, or the company is close to [financial distress](../corporate-finance/financial-distress.md). The ROE test separates them: a P/B of 0.8 with ROE of 4% and a cost of equity of 10% is fair pricing, not a bargain.

## Worked example

Three invented companies, figures in millions except per-share values. Net income is the income available to common shareholders.

| Company | Equity | Preferred | Intangibles | Shares | Price | Net income |
| --- | --- | --- | --- | --- | --- | --- |
| Bank | 120 | 10 | 5 | 10 | 9 | 11.0 |
| Industrial | 80 | 0 | 20 | 4 | 30 | 9.6 |
| Software | 25 | 0 | 15 | 5 | 60 | 10.0 |

```python
# Python 3.12. Book value, tangible book, BVPS and P/B for three invented companies.
# Figures in millions except per-share values.
companies = {
    #            equity, preferred, goodwill+intangibles, shares, price, net income
    "Bank":       (120.0, 10.0,  5.0, 10.0,  9.0,  11.0),
    "Industrial": ( 80.0,  0.0, 20.0,  4.0, 30.0,   9.6),
    "Software":   ( 25.0,  0.0, 15.0,  5.0, 60.0,  10.0),
}
for name, (eq, pref, intang, shares, price, ni) in companies.items():
    common = eq - pref
    bvps = common / shares
    tbvps = (common - intang) / shares
    pb = price / bvps
    roe = ni / common            # year-end common equity, for simplicity
    pe = price / (ni / shares)
    print(f"{name:10} BVPS {bvps:5.2f}  TBVPS {tbvps:5.2f}  P/B {pb:4.2f}  "
          f"P/TB {price / tbvps:5.2f}  ROE {roe:5.1%}  P/E {pe:5.2f}  ROExP/E {roe * pe:4.2f}")
```

Output:

```text
Bank       BVPS 11.00  TBVPS 10.50  P/B 0.82  P/TB  0.86  ROE 10.0%  P/E  8.18  ROExP/E 0.82
Industrial BVPS 20.00  TBVPS 15.00  P/B 1.50  P/TB  2.00  ROE 12.0%  P/E 12.50  ROExP/E 1.50
Software   BVPS  5.00  TBVPS  2.00  P/B 12.00  P/TB 30.00  ROE 40.0%  P/E 30.00  ROExP/E 12.00
```

The last column reproduces P/B, which confirms the identity. The bank trades below book with a 10% ROE: if its cost of equity is above 10%, the discount is fair. The software company's P/B of 12 looks absurd on its own, and it follows from a 40% ROE on a small recorded equity. Its tangible book is 2 per share, so P/TB says nothing useful about it.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "P/B of three example companies"
  x-axis ["Bank", "Industrial", "Software"]
  y-axis "Price-to-book" 0 --> 13
  bar [0.82, 1.5, 12.0]
```

## Trade offs and when to use it

P/B is stable (book value moves less than earnings), it works when earnings are negative, and it gives a floor-like reference for asset-heavy and financial companies. It ignores the value of unrecorded intangibles, depends on accounting choices (historical cost, impairment timing, goodwill), and becomes meaningless with negative or buyback-depleted equity. Use it with ROE, and for intangible-heavy companies prefer earnings, cash flow or [discounted cash flow](../corporate-finance/discounted-cash-flow.md) measures.

## Common mistakes

- **Reading P/B below 1 as "cheap" by default.** Check ROE against the cost of equity and the quality of the assets first.
- **Leaving preferred equity in BVPS.** Common shareholders do not own it.
- **Using the weighted average share count.** BVPS is a point-in-time figure, so use shares outstanding at the balance sheet date.
- **Comparing P/B across industries.** A bank at 1.2 and a software firm at 10 can both be fairly priced.
- **Ignoring goodwill.** Book value inflated by acquisition goodwill overstates the cushion; use tangible book for downside analysis.

## Practice

1. Equity 500, preferred 50, 30 million shares, price 21. What are BVPS and P/B?
2. A company has ROE of 15% and P/E of 14. What P/B does that imply?
3. Why is tangible book value the usual measure for banks?
4. Give two reasons a profitable company can have negative book value.

### Answers

1. BVPS = 450 / 30 = 15, P/B = 21 / 15 = 1.4.
2. 0.15 × 14 = 2.1.
3. Bank assets are mostly financial and measured near fair value, regulators assess capital on tangible equity, and goodwill cannot absorb losses.
4. Large buybacks or dividends that exceed accumulated profits, and losses or write-downs in the past; neither stops current operations from being profitable.

## Further reading

- Investopedia. Book Value: Definition, Meaning, Formula, and Examples. [Link](https://www.investopedia.com/terms/b/bookvalue.asp). An accessible overview of book value for assets and companies.
- Investopedia. Book Value Per Share (BVPS). [Link](https://www.investopedia.com/terms/b/bvps.asp). The BVPS formula and its use.
- Investopedia. Price-to-Book (P/B) Ratio. [Link](https://www.investopedia.com/terms/p/price-to-bookratio.asp). P/B, its interpretation and its limits.
- Investopedia. Market Value. [Link](https://www.investopedia.com/terms/m/marketvalue.asp). Market value as the counterpart of book value.
- Damodaran, A. (2012). *Investment Valuation (3rd ed.)*. Wiley. Derives the justified P/B from ROE, growth and the cost of equity.
- IFRS Foundation. IAS 38 Intangible Assets. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-38-intangible-assets/). Why most internally generated intangibles are not on the balance sheet.
