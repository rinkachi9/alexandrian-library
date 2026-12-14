# Outstanding shares and share count

## Summary

A company's share count has several layers. Authorized shares are the maximum its charter allows. Issued shares are those it has actually created and handed out. Outstanding shares are the issued shares held by investors, which excludes the shares the company has bought back and keeps in treasury. The float is the part of the outstanding shares that can actually trade. Restricted and unregistered shares count as outstanding but cannot be freely sold yet. Fully diluted shares add the shares that options, warrants and convertibles could create. Which count is used changes market capitalization and per-share figures, sometimes by several percent.

*This note is educational. It is not investment or legal advice.*

## Prerequisites

- [Stocks](stocks.md).

## Core concepts

### Definition

- **Authorized shares:** the maximum number of shares the articles of incorporation allow. Raising it needs a shareholder vote. It is a ceiling, not a holding.
- **Issued shares:** shares the company has sold or granted at any point and not cancelled.
- **Treasury shares:** issued shares the company has repurchased and holds. They carry no vote and no dividend. They can be reissued or cancelled (see [share buybacks](../corporate-finance/share-buybacks.md)).
- **Outstanding shares:** issued shares minus treasury shares, that is, all shares held by investors, including insiders. This is the number used for [market capitalization](../fundamental-analysis/market-capitalization-and-enterprise-value.md) and, averaged over the period, for [earnings per share](../fundamental-analysis/earnings-per-share.md).
- **Float (free float):** outstanding shares that are available to trade, which excludes blocks held by insiders, controlling shareholders, governments and holders under lock-up. Index providers weight companies by float-adjusted market capitalization.
- **Fully diluted shares:** outstanding shares plus all shares that could be created by exercising options and warrants, vesting restricted stock units (RSUs) and converting convertible bonds or preferred shares.

The tree below shows how the counts nest inside each other, and where the dilutive securities sit outside the outstanding count.

```mermaid
flowchart TB
  A[Authorized: charter ceiling] --> I[Issued]
  A --> U[Unissued: room for future issuance]
  I --> T[Treasury shares]
  I --> O[Outstanding]
  O --> F[Float: tradable]
  O --> R[Restricted, locked up or held by insiders]
  O --> D[Fully diluted count]
  P[Options, warrants, RSUs, convertibles] --> D
```

### Analogy

Think of a concert venue. Authorized shares are the capacity on the fire certificate. Issued shares are the tickets printed and sold. Treasury shares are tickets the organizer bought back and holds in a drawer. Outstanding shares are tickets in the hands of the public, and the float is the part that their holders may resell today. Options are vouchers that can be turned into tickets later. The analogy breaks on value: an extra concert ticket does not reduce the value of the others, while a new share does dilute each existing holder's claim on profits.

### Restricted and unregistered shares

In the United States, Section 5 of the Securities Act of 1933 requires that an offer or sale of securities be registered with the Securities and Exchange Commission (SEC) unless an exemption applies. Shares sold under an exemption, most often a private placement under Regulation D, or granted to employees and founders, are *unregistered* (also called *restricted*) securities. They are outstanding and carry the usual rights, but the holder cannot freely resell them to the public.

Rule 144 is the main route to resale. Since the 2008 amendments, a holder of restricted securities must wait at least six months after paying for them if the issuer files reports under the Securities Exchange Act, and at least one year if it does not. Affiliates (directors, officers, controlling holders) face further conditions, such as volume limits. Rule 144 is not available for shares issued by a shell company. Separately, an IPO usually comes with a contractual *lock-up*, commonly 180 days, during which insiders agree with the underwriters not to sell. The end of a lock-up raises the float and often weighs on the price.

### How the count changes

| Event | Issued | Outstanding | Effect on each holder |
| --- | --- | --- | --- |
| New issue (secondary offering, employee grants) | up | up | Diluted, unless the price paid is at least the value per share |
| Buyback held in treasury | no change | down | Share of the company rises |
| Cancellation of treasury shares | down | no change | None, already excluded |
| Option exercise or bond conversion | up | up | Diluted |
| Stock split 2 for 1 | doubles | doubles | None, price halves |
| Reverse split 1 for 10 | divides by 10 | divides by 10 | None, price rises tenfold |

### Basic and fully diluted count

The *treasury stock method* estimates how many net shares in-the-money options and warrants add. It assumes that holders exercise, that the company receives the exercise price and that it uses that cash to buy back shares at the current market price. Only the difference is new. Options with an exercise price above the market price are ignored, because they would not be exercised. RSUs have no exercise price and count in full. Convertibles are handled with the *if-converted* method: all conversion shares are added and the interest saved is added back to earnings.

## Worked example

A company has 500 million authorized and 120 million issued shares, of which 20 million are in treasury. Founders and venture funds hold 30 million shares under lock-up. The price is 50. Employees hold 10 million options with an exercise price of 20 and 2 million RSUs.

```python
# Python 3.12. Share count ladder and fully diluted shares (treasury stock method).
authorized = 500_000_000
issued = 120_000_000
treasury = 20_000_000          # bought back and held by the company
outstanding = issued - treasury
insider_locked = 30_000_000    # founders, VC funds under lock-up, restricted shares
float_ = outstanding - insider_locked
print(f"authorized {authorized:,} issued {issued:,} outstanding {outstanding:,} float {float_:,}")

price = 50.0
options, strike = 10_000_000, 20.0  # in the money, so they count
rsus = 2_000_000                    # no exercise price, all count
proceeds = options * strike
repurchased = proceeds / price      # the company is assumed to buy back shares at market price
net_new = options - repurchased
diluted = outstanding + net_new + rsus
print(f"option proceeds {proceeds:,.0f} buy back {repurchased:,.0f} net new {net_new:,.0f}")
print(f"fully diluted {diluted:,.0f}  dilution {diluted / outstanding - 1:.1%}")
print(f"market cap basic {outstanding * price / 1e9:.2f} bn  diluted {diluted * price / 1e9:.2f} bn")
```

Output:

```text
authorized 500,000,000 issued 120,000,000 outstanding 100,000,000 float 70,000,000
option proceeds 200,000,000 buy back 4,000,000 net new 6,000,000
fully diluted 108,000,000  dilution 8.0%
market cap basic 5.00 bn  diluted 5.40 bn
```

The chart compares the four counts of the same company. The step from outstanding to float matters for liquidity and index weight, and the step from outstanding to fully diluted matters for value per share.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Share counts of the example company (millions)"
  x-axis ["Issued", "Outstanding", "Float", "Fully diluted"]
  y-axis "Shares (millions)" 0 --> 130
  bar [120, 100, 70, 108]
```

An investor who values the business at 5.4 billion and divides by 100 million basic shares gets 54 per share, and concludes the stock at 50 is cheap. Divided by 108 million diluted shares, the value is exactly 50. For companies that pay heavily in stock, the gap can decide whether a stock looks cheap.

## Trade offs and when to use it

- **Outstanding** is the reported, auditable number. Use it for market capitalization as data vendors quote it, and use its weighted average for basic EPS.
- **Fully diluted** is the right denominator for valuing one share, because option holders will claim part of the value. It depends on the current price, so it moves with the stock.
- **Float** is the right measure for liquidity, index weight and short interest. A small float can make a stock volatile even if the company is large.
- **Authorized** shares matter only as a signal: a large unissued reserve allows future issuance without a vote.

## Common mistakes

- **Treating authorized shares as outstanding.** Authorized is a ceiling. Market cap uses outstanding shares.
- **Counting treasury shares.** They have no vote, no dividend and no claim on profits.
- **Using the period-end count for EPS.** EPS uses the weighted average for the period (see [earnings per share](../fundamental-analysis/earnings-per-share.md) and [weighted average](../../../formal-sciences/statistics-and-probability/weighted-average.md)).
- **Ignoring stock-based compensation.** Steady option and RSU grants raise the count every year and can cancel out a buyback program.
- **Assuming restricted shares do not exist for the market.** They are outstanding, and their release at the end of a lock-up or holding period can add supply quickly.

## Practice

1. A company has 80 million issued shares and 5 million in treasury. Insiders hold 15 million. What are the outstanding shares and the float?
2. The price is 40. There are 6 million options with an exercise price of 30 and 3 million with an exercise price of 50. How many net shares does the treasury stock method add?
3. After a 3 for 1 split, what happens to the outstanding shares, the price and the market capitalization?
4. Under Rule 144, how long must a non-affiliate wait before reselling restricted shares of a company that files Exchange Act reports?

### Answers

1. Outstanding 75 million, float 60 million.
2. Only the options with an exercise price of 30 are in the money: 6 million - (6 million × 30 / 40) = 1.5 million.
3. Outstanding shares triple, the price falls to about a third and the market capitalization is unchanged.
4. At least six months from full payment for the shares.

## Further reading

- U.S. Securities and Exchange Commission. Revisions to Rules 144 and 145, Small Entity Compliance Guide. [Link](https://www.sec.gov/files/rules144-145-secg.htm). The holding periods and conditions for reselling restricted securities.
- U.S. Securities and Exchange Commission. Securities Act of 1933, Section 5 and Regulation D. [Link](https://www.sec.gov/resources-small-businesses/exempt-offerings). Official overview of registration and the exempt offerings that create unregistered shares.
- Investopedia. Outstanding Shares Definition and How to Locate the Number. [Link](https://www.investopedia.com/terms/o/outstandingshares.asp). Overview of outstanding, issued and treasury shares.
- Investopedia. Unregistered Shares: Overview and Examples. [Link](https://www.investopedia.com/terms/u/unregistered-shares.asp). Restricted and unregistered stock and how it is resold.
- IFRS Foundation. IAS 33 Earnings per Share. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-33-earnings-per-share/). The standard that defines the treasury stock and if-converted methods for diluted share counts.
