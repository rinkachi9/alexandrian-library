# Hurdle rate

## Summary

A hurdle rate is the minimum rate of return that an investment must be expected to earn before it is accepted. It exists because money has an opportunity cost: capital put into one project cannot earn a return elsewhere at similar risk. Companies usually start from their [weighted average cost of capital (WACC)](wacc.md), add a premium for the risk of the specific project, and accept a project when its expected return beats that rate. In private equity and other funds, the hurdle rate (preferred return) is a contractual return, typically 8% a year, that investors receive before the manager earns any share of the profit.

*This note is educational. It is not investment, tax or accounting advice.*

## Prerequisites

- [Time value of money](time-value-of-money.md).
- [Weighted average cost of capital (WACC)](wacc.md), which supplies the floor of the rate.
- [Net present value (NPV)](net-present-value.md) and [internal rate of return (IRR)](internal-rate-of-return.md), the two rules that use the rate.

## Core concepts

### Definition

The *hurdle rate* (also *required rate of return* or *minimum acceptable rate of return*, MARR) is the lowest annual return at which an investment is worth making. It has two uses:

- **Capital budgeting.** It is the discount rate in NPV and the benchmark for IRR. Accept a project when NPV at the hurdle rate is positive, which for a conventional project is the same as IRR above the hurdle rate.
- **Fund contracts.** It is the *preferred return* that limited partners (LPs, the investors) must receive before the general partner (GP, the manager) gets *carried interest*, its share of the profit.

### Analogy

Think of a high jump bar. The bar height is set before anyone jumps, and a jump that clears 1.9 m when the bar is at 2.0 m counts for nothing, however good it looked. The bar is not chosen by the jumper: it is set by what the alternatives already achieve. The analogy breaks in one place: in finance the bar should move with the event. A riskier project faces a higher bar, while a high jump bar is the same for everyone.

### Mechanism: how a company sets the rate

The rate is built from the cost of the money plus adjustments for risk and constraints.

```mermaid
flowchart LR
  RF[Risk-free rate] --> W[WACC]
  CE[Cost of equity and debt] --> W
  W --> D[Divisional rate]
  D --> P[Project premium]
  P --> H[Hurdle rate]
  C[Capital and staff limits] --> H
  H --> R{Expected return above hurdle?}
  R -->|yes| A[Accept]
  R -->|no| X[Reject]
```

The diagram reads left to right: the cost of capital is the floor, and risk and capacity add to it.

1. **Floor: the cost of capital.** WACC is the return that lenders and shareholders require for the company's average risk. A project below it destroys value.
2. **Divisional rate.** A conglomerate with a utility arm and a biotech arm should not use one rate. Each division gets a rate based on the beta of comparable pure-play companies.
3. **Project premium.** New markets, new technology and foreign currency exposure add a few percentage points. Projects that only cut costs in a known process can use a rate below WACC.
4. **Rationing.** When capital or skilled managers are scarce, firms raise the rate to ration projects.

**Evidence from practice.** Firms set hurdle rates well above their estimated cost of capital. In a survey of 127 firms, Jagannathan, Matsa, Meier and Tarhan (2016) found discount rates averaging about twice the cost of financial capital. They explain the gap mainly by limited management capacity and by firms keeping slack for better future projects, and less by debt markets. Graham and Harvey (2001) found that most US CFOs estimate the cost of equity with the capital asset pricing model (CAPM), and that many apply a single company-wide rate instead of a project-specific one, the error the worked example shows.

### The fund meaning: preferred return and waterfall

In a private equity, venture or real estate fund the hurdle rate is written into the limited partnership agreement. Proceeds pass through a *distribution waterfall*:

1. **Return of capital.** LPs get back what they contributed.
2. **Preferred return.** LPs get the hurdle return on that capital, commonly 8% a year compounded.
3. **Catch-up.** The GP receives most or all of the next distributions until it has its agreed share (usually 20%) of all profit so far.
4. **Carried interest split.** The rest is split, usually 80% to LPs and 20% to the GP.

In a *European* (whole-fund) waterfall the GP earns carry only after LPs have their capital and preferred return on the whole fund. In an *American* (deal-by-deal) waterfall carry is paid deal by deal, so the GP is paid earlier, and LPs rely on a *clawback* clause if later deals lose money. A *hard* hurdle pays carry only on profit above the hurdle and has no catch-up. A *soft* hurdle, with a catch-up, gives the GP its full 20% of all profit once the hurdle is cleared.

### Personal investing

An individual uses the same idea as a *required return*: a rental flat, a business or an active fund is worth choosing only if its expected return beats what a low-cost index fund or government bonds give for similar risk. Paying off a loan at 9% is a risk-free 9% return, so it sets a hurdle for any investment funded instead.

## Worked example

**Project selection.** A company has a WACC of 9%. Each project costs 1,000 and pays a level cash flow for five years. The finance team sets risk-adjusted hurdles: 7% for a low-risk cost-cutting project, 9% for an average expansion and 15% for entry into a new country.

```python
# Python 3.12. One company-wide WACC against risk-adjusted hurdle rates.
def npv(rate, invest, cf, years):
    return -invest + sum(cf / (1 + rate) ** t for t in range(1, years + 1))

def annuity_cf(invest, irr, years):
    # yearly cash flow that makes the project's IRR exactly `irr`
    return invest * irr / (1 - (1 + irr) ** -years)

wacc = 0.09
projects = {  # name: (IRR, risk-adjusted hurdle)
    "A: cost cutting in existing plant": (0.085, 0.07),
    "B: capacity expansion": (0.100, 0.09),
    "C: entry into a new country": (0.120, 0.15),
}
for name, (irr, hurdle) in projects.items():
    cf = annuity_cf(1000, irr, 5)
    print(f"{name:36} IRR {irr:5.1%} | at WACC 9%: NPV {npv(wacc, 1000, cf, 5):6.1f} "
          f"{'accept' if irr > wacc else 'reject'} | at hurdle {hurdle:4.1%}: "
          f"NPV {npv(hurdle, 1000, cf, 5):6.1f} {'accept' if irr > hurdle else 'reject'}")
```

Output:

```text
A: cost cutting in existing plant    IRR  8.5% | at WACC 9%: NPV  -12.9 reject | at hurdle 7.0%: NPV   40.5 accept
B: capacity expansion                IRR 10.0% | at WACC 9%: NPV   26.1 accept | at hurdle 9.0%: NPV   26.1 accept
C: entry into a new country          IRR 12.0% | at WACC 9%: NPV   79.0 accept | at hurdle 15.0%: NPV  -70.1 reject
```

With one company-wide rate the company rejects the safe project A and accepts the risky project C. With risk-adjusted hurdles the decisions flip. A single rate pushes capital toward risky projects and away from safe ones. The chart compares each project's IRR with its hurdle.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "IRR (blue) against risk-adjusted hurdle (red), percent"
  x-axis ["A cost cutting", "B expansion", "C new country"]
  y-axis "Percent" 0 --> 16
  bar [8.5, 10.0, 12.0]
  bar [7.0, 9.0, 15.0]
```

**Fund waterfall.** LPs commit 100 to a fund with an 8% compounded preferred return, a 100% GP catch-up and 20% carry. Everything is returned after five years.

```python
# Python 3.12. European (whole-fund) waterfall: 8% compounded preferred
# return, 100% GP catch-up, then an 80/20 split (20% carried interest).
def waterfall(capital, proceeds, years, pref=0.08, carry=0.20):
    left = proceeds
    roc = min(left, capital); left -= roc                     # 1. return of capital
    pref_amt = min(left, capital * ((1 + pref) ** years - 1)); left -= pref_amt  # 2. preferred return
    catch_up = min(left, pref_amt * carry / (1 - carry)); left -= catch_up       # 3. GP catch-up
    lp_split, gp_split = left * (1 - carry), left * carry        # 4. 80/20 split
    lp = roc + pref_amt + lp_split
    gp = catch_up + gp_split
    return roc, pref_amt, catch_up, lp_split, gp_split, lp, gp

for proceeds in (130, 180):
    roc, p, c, l4, g4, lp, gp = waterfall(100, proceeds, 5)
    profit = proceeds - 100
    print(f"proceeds {proceeds}: capital {roc:.2f}, pref {p:.2f}, catch-up {c:.2f}, "
          f"split LP {l4:.2f} GP {g4:.2f} -> LP {lp:.2f}, GP {gp:.2f} "
          f"({gp / profit:.1%} of profit)")
```

Output:

```text
proceeds 130: capital 100.00, pref 30.00, catch-up 0.00, split LP 0.00 GP 0.00 -> LP 130.00, GP 0.00 (0.0% of profit)
proceeds 180: capital 100.00, pref 46.93, catch-up 11.73, split LP 17.07 GP 4.27 -> LP 164.00, GP 16.00 (20.0% of profit)
```

At 130 the fund earned about 5.4% a year, below the 8% hurdle (which needs 146.93), so the GP gets no carry. At 180 the hurdle is cleared, the catch-up restores the GP to 20% of the profit of 80, and the GP ends with 16. Fees are ignored, and the numbers are invented.

## Trade offs and when to use it

A hurdle rate turns a judgment about risk into one number that every project must beat, which makes decisions consistent and easy to delegate. The costs:

- **It is an estimate.** It inherits every error in WACC (beta, the market risk premium) and adds a premium that is often set by habit.
- **Too high a rate** rejects positive-NPV projects and leaves cash idle, the pattern Jagannathan and others observed. **Too low a rate** funds value-destroying projects.
- **Strategic options** (a small project that opens a market) are hard to value with a single rate. Real option analysis or scenario analysis complements it.
- **For mutually exclusive projects** compare NPVs at the hurdle rate, not IRRs, because IRR ignores scale (see [capital budgeting methods](capital-budgeting-methods.md)).

In funds the hurdle aligns the manager with investors, but a catch-up means that once returns clear the hurdle, the GP's share is the same as with no hurdle at all.

## Common mistakes

- **One rate for every project.** Fix: set divisional or project rates from the risk of comparable businesses, as the example shows.
- **Using the interest rate on debt as the hurdle.** Equity is more expensive than debt. Fix: start from WACC.
- **Adding premiums twice.** Cutting the cash flow forecast for risk and also raising the rate double counts. Fix: adjust one or the other, and state which.
- **Confusing hurdle and target.** The hurdle is the minimum. A project that just clears it adds little value and leaves no room for forecast error.
- **Reading a fund's "8% hurdle" as a guaranteed return.** It is a priority in the order of payment, not a promise.

## Practice

1. A company's WACC is 10%. A project in a new market has a premium of 4 points and an IRR of 12%. Accept or reject?
2. Why does using WACC for every project shift capital toward risky projects?
3. A fund returns 140 on 100 after four years, with an 8% compounded hurdle. Does the GP earn carry in a European waterfall?
4. What is the difference between a hard and a soft hurdle?

### Answers

1. Reject: the hurdle is 14% and the IRR is 12%.
2. Risky projects are judged against a rate below their true cost of capital and look better than they are, while safe projects face a rate above theirs.
3. No. 100 × 1.08^4 ≈ 136.05 is the hurdle, so the GP is in the catch-up zone and gets only the excess, about 3.95, not a full 20% of profit.
4. A hard hurdle pays carry only on the profit above the hurdle. A soft hurdle has a catch-up, so after the hurdle is cleared the GP receives its share of all profit.

## Further reading

- Jagannathan, R., Matsa, D. A., Meier, I., Tarhan, V. (2016). Why do firms use high discount rates? *Journal of Financial Economics*, 120(3), 445-463. [DOI](https://doi.org/10.1016/j.jfineco.2016.01.012). Survey evidence that hurdle rates average about twice the cost of capital, and why.
- Graham, J. R., Harvey, C. R. (2001). The theory and practice of corporate finance: evidence from the field. *Journal of Financial Economics*, 60(2-3), 187-243. [DOI](https://doi.org/10.1016/S0304-405X(01)00044-7). How CFOs estimate the cost of capital and choose discount rates.
- Brealey, R. A., Myers, S. C., Allen, F., Edmans, A. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Company and project cost of capital.
- Damodaran, A. Damodaran Online: cost of capital by industry. [Link](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datacurrent.html). Industry betas and costs of capital for divisional rates.
- Institutional Limited Partners Association (ILPA). ILPA Principles 3.0 (2019). [Link](https://ilpa.org/industry-guidance/principles-best-practices/). Investor guidance on fund terms, including waterfalls, hurdles and clawbacks.
