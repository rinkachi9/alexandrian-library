# Retirement saving

## Summary

Retirement saving is building a pool of assets during working life that pays for spending after work stops. The two levers that matter most are time and the savings rate: money invested early compounds for decades, so starting ten years earlier can roughly double the result for the same monthly amount. Most countries combine a public pension, workplace plans and individual tax-advantaged accounts, and the tax relief of those accounts is worth using before saving in an ordinary taxable account. How much is enough depends on the spending you expect in retirement, not on a fixed percentage of income.

*This note is educational. It is not investment, tax or legal advice. Account rules and limits change every year.*

## Prerequisites

- [Personal finance basics](personal-finance-basics.md), for the overall priority order.
- [Emergency fund](emergency-fund.md), which comes before long-term saving.
- [Time value of money](../corporate-finance/time-value-of-money.md), for compounding.

## Core concepts

### Definition

*Retirement saving* is regular investment of part of current income into assets meant to be drawn down after the end of paid work. It differs from other saving in three ways: the horizon is long (often 30 to 40 years), the money is often locked in accounts with tax relief and withdrawal rules, and the drawdown phase itself can last 25 years or more.

### Analogy

Planting an orchard. A tree planted at 25 bears fruit for decades before you retire, and one planted at 45 has far less time to grow. Tax-advantaged accounts are a fenced plot where the state takes a smaller share of the harvest, in exchange for not letting you pick the fruit early. The analogy breaks because trees grow predictably, while investment returns vary widely from year to year, and a bad decade just before retirement can hurt more than a bad decade at the start.

### Why starting early matters

With compound growth, each contribution grows for the years remaining until retirement. Contributions made in the first decade of saving grow for 30 or 40 years and end up making most of the final balance. The worked example quantifies this.

### How much to save

Two numbers frame the target:

- **Savings rate:** the share of gross income put aside. Common guidance of 10% to 15% of income, including any employer contribution, is a rule of thumb that assumes saving from the mid 20s and a public pension on top.
- **Income replacement ratio:** retirement income as a share of pre-retirement income. Planners often quote 70% to 80%, on the grounds that work costs and saving stop. The figure is a rough guide: a person who has paid off a home needs less, one with health costs or rent may need more. A better method is to estimate actual retirement spending.

The size of the pool needed to sustain a given spending level is covered by the 4% rule in [financial rules of thumb](financial-rules-of-thumb.md#the-4-rule), with its limits.

### Three pillars

The World Bank (1994) described pension systems as three pillars, and many countries, Poland among them, use the same structure.

```mermaid
flowchart TB
  R[Retirement income] --> P1[Pillar 1: public pension]
  R --> P2[Pillar 2: workplace plans]
  R --> P3[Pillar 3: voluntary individual saving]
  P1 --> E1["Pay-as-you-go: today's workers fund today's retirees (ZUS, US Social Security)"]
  P2 --> E2["Employer and employee contributions (PPK, US 401(k))"]
  P3 --> E3["Personal tax-advantaged accounts (IKE, IKZE, IRA) and taxable investing"]
```

The diagram shows that the public pension is only one of three sources. In ageing populations the first pillar is expected to replace a falling share of wages, which is the main argument for the other two.

### Tax-advantaged accounts

The tax relief comes in two forms. A *traditional* (tax-deferred) account lets you contribute from pre-tax income and taxes the withdrawals. A *Roth-type* (tax-exempt) account takes contributions from taxed income and makes qualified withdrawals tax-free. The first is better if your tax rate in retirement will be lower than today, the second if it will be higher.

| Account | Country | Mechanism |
| --- | --- | --- |
| 401(k) | US | Workplace plan. Contributions from salary, often with an employer match. Traditional or Roth version. |
| IRA (traditional or Roth) | US | Individual account opened at a broker. Same tax logic as above. |
| PPK (Pracownicze Plany Kapitałowe) | Poland | Workplace plan with automatic enrollment and an opt-out. Contributions from the employee and the employer, plus state payments (a welcome payment and an annual payment). |
| IKE (Indywidualne Konto Emerytalne) | Poland | Contributions from taxed income. No capital gains tax if withdrawn after retirement age under the stated conditions. |
| IKZE (Indywidualne Konto Zabezpieczenia Emerytalnego) | Poland | Contributions deduct from the income tax base. Withdrawals after age 65 are taxed at a flat reduced rate. |

Each account has a yearly contribution limit that is updated every year. Check the current figures with the IRS for US accounts and at gov.pl and mojeppk.pl for Polish ones.

### The order within retirement saving

After the starter emergency fund, the order in [personal finance basics](personal-finance-basics.md#mechanism-a-priority-order) applies. Within the retirement part, the usual sequence is: take the full employer match first (it is an immediate return of 50% to 100% on the matched amount), then fill tax-advantaged accounts, and only then invest in a taxable account.

## Worked example

Three people save 500 a month until 65, earning an assumed real return of 5% a year (real means after inflation, so the results are in today's money). They start at 25, 35 and 45.

```python
# Python 3.12. Same monthly saving, three starting ages, 5% assumed real return a year.
monthly, rate, end_age = 500, 0.05, 65
r = (1 + rate) ** (1 / 12) - 1      # monthly rate equivalent to 5% a year
def balance(start_age, stop_age=end_age):
    b = 0.0
    for _ in range((stop_age - start_age) * 12):
        b = b * (1 + r) + monthly
    return b
for start in (25, 35, 45):
    paid = (end_age - start) * 12 * monthly
    print(f"start {start}: paid in {paid:>9,.0f}  balance at 65 {balance(start):>11,.0f}")
```

Output:

```text
start 25: paid in   240,000  balance at 65     741,262
start 35: paid in   180,000  balance at 65     407,688
start 45: paid in   120,000  balance at 65     202,902
```

The person who starts at 25 pays in 60,000 more than the one who starts at 35 and ends with 333,574 more. Ten extra years of contributions, early in the horizon, nearly double the result. The 5% return is an assumption for illustration, not a forecast, and real returns vary year by year.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Paid in and balance at 65 (thousands)"
  x-axis ["Start 25", "Start 35", "Start 45"]
  y-axis "Thousands" 0 --> 800
  bar [240, 180, 120]
  bar [741, 408, 203]
```

The blue bars are the amounts paid in and the red bars the balances at 65.

## Trade offs and when to use it

Locking money in a retirement account buys tax relief and protection from your own impulses, and the price is reduced access: early withdrawals usually lose the relief and may carry a penalty (in the US typically 10% before age 59 and a half, with exceptions). Saving too early at the cost of high-interest debt or no cash buffer is a mistake, as is saving nothing until the 40s. The tax rules can change during a 40-year horizon, so spreading savings between traditional and Roth-type treatment hedges against that political risk.

## Common mistakes

- **Leaving the employer match unused.** It is the highest certain return available to most employees.
- **Withdrawing or opting out when changing jobs.** Move the account instead, so the compounding continues.
- **Holding only cash for decades.** A long horizon can carry more equity risk. See [asset allocation](../portfolio-management/asset-allocation.md).
- **Ignoring fees.** A 1% yearly fee over 40 years takes a large share of the final balance. Compare costs in [funds and ETFs](../financial-instruments/funds-and-etfs.md).
- **Planning on a nominal return.** Use real returns, or the balance looks larger than its purchasing power.

## Practice

1. An employer matches 50% of contributions up to 6% of salary. Salary is 60,000. How much free money does a 6% contribution bring each year?
2. You expect a lower tax rate in retirement than today. Which type of account favors you, and why?
3. Why does the saver who starts at 25 end with much more than the one who starts at 35, if the monthly amount is the same?

### Answers

1. 6% of 60,000 is 3,600, and the match is half of that: 1,800 a year.
2. A traditional (tax-deferred) account, because you deduct now at the higher rate and pay tax later at the lower one.
3. The early contributions compound for the longest time, so they produce most of the final balance.

## Further reading

- Investopedia. How to Start Saving for Retirement. [Link](https://www.investopedia.com/articles/personal-finance/051613/how-start-saving-retirement.asp). A short guide to the first steps and account types in the US.
- World Bank (1994). *Averting the Old Age Crisis: Policies to Protect the Old and Promote Growth*. Oxford University Press. The origin of the three-pillar model.
- Internal Revenue Service. Retirement plans. [Link](https://www.irs.gov/retirement-plans). Current US contribution limits and rules for 401(k) and IRA accounts.
- Polski Fundusz Rozwoju. mojePPK. [Link](https://www.mojeppk.pl/). Official information on PPK contributions and state payments.
- OECD. Pensions at a Glance. [Link](https://www.oecd.org/en/publications/serials/pensions-at-a-glance_19991363.html). Cross-country data on replacement rates and pension systems.
