# Share buybacks

## Summary

A share buyback (share repurchase) is a company buying its own shares from shareholders, which returns cash to them and reduces the number of shares outstanding. It is the main alternative to a dividend. A buyback raises earnings per share only when the earnings given up by spending the cash are smaller than the earnings of the shares retired, and it always lowers equity, so book value per share falls and return on equity and debt-to-equity rise. Whether it creates value depends on the price paid compared with the intrinsic value of the shares, not on the change in EPS.

*This note is educational. It is not investment, tax or legal advice.*

## Prerequisites

- [Equity](../accounting-basics/equity.md) and [outstanding shares](../financial-instruments/outstanding-shares.md).
- [Earnings per share](../fundamental-analysis/earnings-per-share.md).
- [Dividends](../financial-instruments/dividends.md), the alternative way to return cash.

## Core concepts

### Definition

A *share buyback* is the purchase by a company of its own issued shares. The repurchased shares are either *cancelled* (the share capital is reduced) or held as *treasury shares*, which carry no vote and no dividend and can later be reissued, for example to employees. In both cases they drop out of shares outstanding, and the cost is deducted from equity. A buyback is a *payout*: like a dividend, cash leaves the company and goes to owners.

### Analogy

Four friends own a pizzeria equally. One wants out, and the business pays her from its cash box for her quarter. The other three now own a third each of a business that has less cash. Whether they are richer depends on the price: paying her less than a quarter of the true value makes them richer, paying more makes them poorer. The analogy breaks because in a listed company the sellers are anonymous and price is set by the market, so the remaining owners cannot negotiate.

### Mechanism: methods

| Method | How it works | Typical use |
| --- | --- | --- |
| Open market repurchase | A broker buys shares on the exchange over months under a board authorization | Most common, flexible, can stop anytime |
| Fixed-price tender offer | The company offers to buy a set number of shares at a premium within a deadline | Large, fast return of cash, a strong signal |
| Dutch auction tender | Shareholders state the lowest price they accept within a range, and the company pays the lowest price that fills the target | Large buybacks at the lowest clearing price |
| Accelerated share repurchase (ASR) | A bank delivers most shares at once, borrows them, and buys in the market over time, and the final price is settled at the average | Immediate EPS effect with a price averaged over time |
| Private or targeted repurchase | Shares bought directly from one holder | Exiting a large holder |

### Mechanism: effects on the numbers

```mermaid
flowchart LR
  B[Buyback] --> S[Fewer shares]
  B --> C[Less cash or more debt]
  C --> I[Lower interest income or higher interest cost]
  C --> E[Lower equity]
  S --> EPS[EPS: up or down]
  I --> EPS
  E --> BV[BVPS down if price above book]
  E --> ROE[ROE up]
  E --> DE[Debt-to-equity up]
```

The diagram shows the two channels: fewer shares and a smaller balance sheet.

- **EPS** rises only if the *earnings yield* of the shares (EPS / price, the inverse of P/E) exceeds the *after-tax cost of the cash*: the interest given up on cash, or the interest paid on new debt, times (1 minus the tax rate). A company with a P/E of 20 has an earnings yield of 5%, so the buyback is accretive when funded with money that costs less than 5% after tax.
- **Book value per share** falls when shares are bought above book value, and rises when they are bought below it (see [book value and price-to-book](../fundamental-analysis/book-value-and-price-to-book.md)).
- **ROE** and **debt-to-equity** rise mechanically because equity shrinks (see [return on equity](../fundamental-analysis/return-on-equity.md) and [debt-to-equity ratio](../fundamental-analysis/debt-to-equity-ratio.md)). The higher ROE says nothing about better operations.

### Why companies buy back

- **Flexibility.** A dividend creates an expectation of repeating it, and a cut is punished. A buyback can be stopped without a signal of distress, so it suits cash flows that vary.
- **Tax.** In many countries a sale by the shareholder is taxed as a capital gain, often later or at a lower rate than a dividend, and only the shareholders who sell are taxed.
- **Signalling.** Management may buy because it thinks the shares are cheap. Tender offers at a premium are the strongest form of this signal.
- **Offsetting dilution** from employee share options and stock awards.
- **Capital structure.** Funding a buyback with debt raises leverage toward a target (see [WACC](wacc.md)).

### Regulation

- **United States.** SEC Rule 10b-18 gives a safe harbor from market manipulation claims if, each day, the issuer uses one broker, avoids the opening trade and the last 30 minutes (10 minutes for the most liquid shares), pays no more than the highest independent bid or last independent trade, and buys no more than 25% of the average daily trading volume. Since 2023 a 1% excise tax (Internal Revenue Code section 4501, from the Inflation Reduction Act of 2022) applies to the fair market value of shares repurchased by listed US corporations, net of shares issued in the same year.
- **European Union.** Under the Market Abuse Regulation (MAR, Regulation 596/2014, Article 5) and Delegated Regulation 2016/1052, a buyback is exempt from market abuse rules if its purpose is to reduce capital or to meet obligations from convertible debt or employee share plans, it is disclosed, and daily purchases stay within 25% of average daily volume. Company law sets the authorization: in Poland the general meeting must authorize the purchase under the Commercial Companies Code.

## Worked example

A company has net income of 100 million, 100 million shares at a price of 20 (P/E 20, earnings yield 5%), equity of 800 million, debt of 400 million and a 21% tax rate. It spends 200 million to buy 10 million shares. Two funding options: cash that earns 2%, or new debt at 7%.

```python
# Python 3.12. A 200m buyback at a price of 20, funded with cash or with new debt.
ni, shares, price = 100.0, 100.0, 20.0     # millions, millions of shares, per share
equity, debt, tax = 800.0, 400.0, 0.21
spend = 200.0
bought = spend / price
print(f"before: EPS {ni / shares:.3f}, BVPS {equity / shares:.2f}, "
      f"ROE {ni / equity:.1%}, D/E {debt / equity:.2f}, earnings yield {ni / shares / price:.1%}")
for label, rate, new_debt in (("cash earning 2%", 0.02, 0.0), ("debt at 7%", 0.07, spend)):
    after_tax_cost = rate * (1 - tax)
    ni2 = ni - spend * after_tax_cost
    sh2, eq2, d2 = shares - bought, equity - spend, debt + new_debt
    print(f"{label:16}: after-tax cost {after_tax_cost:.2%}, EPS {ni2 / sh2:.3f} "
          f"({ni2 / sh2 / (ni / shares) - 1:+.1%}), BVPS {eq2 / sh2:.2f}, "
          f"ROE {ni2 / eq2:.1%}, D/E {d2 / eq2:.2f}")
```

Output:

```text
before: EPS 1.000, BVPS 8.00, ROE 12.5%, D/E 0.50, earnings yield 5.0%
cash earning 2% : after-tax cost 1.58%, EPS 1.076 (+7.6%), BVPS 6.67, ROE 16.1%, D/E 0.67
debt at 7%      : after-tax cost 5.53%, EPS 0.988 (-1.2%), BVPS 6.67, ROE 14.8%, D/E 1.00
```

Funded with cash, the buyback is accretive because 1.58% is below the 5% earnings yield. Funded with debt, it is dilutive because 5.53% is above it, yet ROE still rises, which shows why ROE after a buyback must be read with care. Book value per share falls in both cases because the shares were bought at 2.5 times book. The 1% US excise tax and fees are ignored, and the numbers are invented.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "EPS before and after the buyback"
  x-axis ["Before", "Cash funded", "Debt funded"]
  y-axis "EPS" 0.9 --> 1.1
  bar [1.000, 1.076, 0.988]
```

**Value test.** EPS accretion is not value creation. If the intrinsic value is 25 a share and the company pays 20, the remaining shareholders gain 5 per share bought. If the intrinsic value is 15, they lose 5 per share, even though EPS rose in the cash case.

## Trade offs and when to use it

A buyback suits a company with surplus cash, no investment that beats its [hurdle rate](hurdle-rate.md), and shares that trade at or below intrinsic value. It is the wrong choice when:

- the shares are expensive, so cash is transferred from staying to departing shareholders;
- it is funded with debt that leaves too little margin for a downturn (see [financial distress](financial-distress.md));
- it crowds out investments with positive NPV;
- the main purpose is to hit an EPS target that drives management pay.

**Criticism and evidence.** Critics, such as Lazonick (2014), argue that large buybacks divert cash from investment and wages and serve executive pay tied to EPS. Defenders, such as Fried and Wang (2018), respond that net shareholder payouts are smaller than the gross buyback totals suggest, because companies also issue shares, and that cash returned is reinvested elsewhere in the economy. Studies of long-run returns after open market buyback announcements (Ikenberry, Lakonishok and Vermaelen, 1995) found positive abnormal returns, mostly for firms with low price-to-book, which supports the signalling view for undervalued firms. The evidence is debated, and results depend on period and method.

## Common mistakes

- **Treating higher EPS as proof of value.** Fix: compare the price paid with intrinsic value.
- **Counting announced buybacks as done.** An authorization is a ceiling, and many programs are not completed. Fix: check the shares actually retired in the cash flow statement and share count.
- **Ignoring dilution.** A buyback that only offsets new employee shares returns no net cash per share. Fix: look at the net change in shares outstanding.
- **Reading the ROE jump as better performance.** Fix: recompute ROE on pre-buyback equity or use return on invested capital.
- **Forgetting the funding.** Debt-funded buybacks change risk. Fix: check leverage and interest cover after the buyback.

## Practice

1. A company has a P/E of 25. Is a buyback funded by debt at 6% with a 25% tax rate accretive to EPS?
2. A company with BVPS of 10 buys shares at 8. What happens to BVPS?
3. Why can a buyback raise ROE while lowering EPS?
4. Give two reasons a company may prefer a buyback to a special dividend.

### Answers

1. The earnings yield is 4%, and the after-tax cost is 4.5%, so it is slightly dilutive.
2. It rises, because shares are retired at less than their book value.
3. ROE has equity in the denominator, which falls by the full buyback amount, while net income falls only by the lost interest.
4. Flexibility, as it creates no expected repeat, and tax, as only selling shareholders realize a gain, often taxed later or at a lower rate.

## Further reading

- U.S. Securities and Exchange Commission. Rule 10b-18, Purchases of certain equity securities by the issuer and others (17 CFR 240.10b-18). [Link](https://www.law.cornell.edu/cfr/text/17/240.10b-18). The four conditions of the safe harbor.
- Internal Revenue Service (2025). Final regulations on the excise tax on repurchase of corporate stock, section 4501. [Link](https://www.federalregister.gov/documents/2025/11/24/2025-20721/excise-tax-on-repurchase-of-corporate-stock). Scope and netting of the 1% tax.
- European Union (2014). Regulation (EU) No 596/2014 on market abuse, Article 5, and Commission Delegated Regulation (EU) 2016/1052. [Link](https://eur-lex.europa.eu/eli/reg/2014/596/oj). Conditions of the EU buyback exemption.
- Ikenberry, D., Lakonishok, J., Vermaelen, T. (1995). Market underreaction to open market share repurchases. *Journal of Financial Economics*, 39(2-3), 181-208. [DOI](https://doi.org/10.1016/0304-405X(95)00826-Z). Long-run returns after buyback announcements.
- Lazonick, W. (2014). Profits without prosperity. *Harvard Business Review*, 92(9), 46-55. The critical view.
- Fried, J. M., Wang, C. C. Y. (2018). Are buybacks really shortchanging investment? *Harvard Business Review*, 96(2), 88-95. The reply on net payouts.
- Brealey, R. A., Myers, S. C., Allen, F., Edmans, A. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Payout policy, dividends against repurchases.
