# Loans

## Summary

A loan is a contract in which a lender (the creditor) gives a borrower (the debtor) a sum of money now, and the borrower promises to repay it with interest on a schedule. Loans differ in how the money can be drawn (once or repeatedly), how it is repaid (level payments, equal principal or one final payment), whether the rate is fixed or variable and what protects the lender (collateral and covenants). The repayment structure alone can change the total interest on the same amount by more than half.

*This note is educational. It is not financial or legal advice.*

## Prerequisites

- [Interest rates](interest-rates.md) and [debt](debt.md), which covers secured and unsecured debt, leverage and default risk.

## Core concepts

### Definition

A *loan* is a form of [debt](debt.md) in which a specific amount, the *principal*, is advanced under a written agreement that fixes the interest rate, the *term* (time to final repayment), the repayment schedule, fees, collateral if any, and the conditions under which the lender can demand early repayment. A bond is also debt, but it is a tradable security sold to many investors, while a loan is usually a bilateral contract that stays with the lender (see [bonds](../financial-instruments/bonds.md)).

### Creditors and debtors

A *creditor* is any party to whom money is owed. A lender is the creditor of a loan, but suppliers who deliver on payment terms (trade creditors), employees owed wages and the tax authority are creditors too, without any loan. A *debtor* is the party that owes. Creditors are commonly split into:

- **Secured creditors,** who hold a claim on specific collateral and are paid from it first in insolvency.
- **Unsecured creditors,** who rank behind them and share what is left. Within this group, statutes and contracts create further ranks (subordinated debt is paid after senior debt).

On the creditor's balance sheet the loan is an asset (a receivable). On the debtor's it is a [liability](../accounting-basics/liabilities.md). What happens to creditors when a borrower cannot pay is in [financial distress](../corporate-finance/financial-distress.md).

### Analogy

A loan is like renting money. The rent is the interest, the lease term is the loan term, and the deposit is the collateral. The analogy breaks at repayment: a rented flat is returned as the same flat, while borrowed money is returned bit by bit, and the schedule of those returns changes how much rent is paid in total.

### Types

| Dimension | Options | What it changes |
| --- | --- | --- |
| Drawing | Term loan (one disbursement) or revolving facility (draw, repay and redraw up to a limit, such as a credit line or overdraft) | Revolving credit charges interest only on what is used, and often a commitment fee on the unused part |
| Repayment | Amortizing (annuity or equal principal), interest-only with a balloon, bullet (all principal at maturity) | Cash needed each period and total interest |
| Rate | Fixed, or variable (a reference rate such as SOFR, EURIBOR or WIBOR plus a margin) | Who carries interest rate risk: the lender with fixed, the borrower with variable |
| Security | Secured or unsecured, see [debt](debt.md#types) | Rate, and what the lender can seize |
| Borrower | Consumer (personal, car, [mortgage](mortgages.md)) or commercial (working capital, investment, acquisition finance) | Consumer loans are covered by consumer protection law, commercial loans rely on negotiated covenants |
| Number of lenders | Bilateral, or syndicated (a group of banks shares one large loan under one agreement, led by an arranger) | Syndication spreads the risk of very large loans |

### Mechanism: the repayment schedule

For an amortizing loan with level payments (an *annuity*), principal P, rate per period r and n periods:

```text
payment = P × r / (1 - (1 + r) ^ -n)
interest in a period = opening balance × r
principal in a period = payment - interest
```

Interest is always charged on the balance still owed, so early payments are mostly interest and later ones mostly principal. An *equal principal* schedule repays the same principal each period, so payments start high and fall. A *bullet* loan pays only interest until maturity and returns the whole principal at the end, which keeps the balance, and therefore the interest, at its maximum for the whole term. The [mortgages](mortgages.md) note applies the annuity formula to a 30-year home loan.

### Covenants and default

*Covenants* are promises in the loan agreement beyond paying on time. *Affirmative* covenants require actions (deliver quarterly accounts, keep insurance). *Negative* covenants forbid actions (no new secured debt, no dividends above a limit). *Financial* covenants set ratio limits, such as net debt below 3 times EBITDA or interest cover above 4 (see [EBITDA](../corporate-finance/ebitda.md)). Missing a payment is a *payment default*. Breaking a covenant is a *technical default*. Either can let the lender *accelerate* the loan, that is, demand the whole balance at once, which is why lenders often renegotiate (a *waiver* or *amendment*) rather than accelerate.

### Lifecycle

The flowchart shows the stages of one loan, from the application to the final payment or to recovery when it goes wrong.

```mermaid
flowchart LR
  A[Application] --> U[Underwriting: income, credit history, collateral]
  U -->|approved| C[Agreement and conditions]
  U -->|declined| X[No loan]
  C --> D[Disbursement]
  D --> S[Servicing: payments, covenant checks]
  S --> R[Repaid in full]
  S -->|default| W[Workout or recovery]
```

## Worked example

A company borrows 100,000 for five years at 8% a year with annual payments. The script compares three repayment structures.

```python
# Python 3.12. A 100,000 five-year business loan at 8% a year, annual payments.
# Three repayment structures: annuity (level payment), equal principal, bullet.
P, r, n = 100_000, 0.08, 5
pay = P * r / (1 - (1 + r) ** -n)
print(f"annuity payment {pay:,.2f}")
bal, tot = P, 0.0
print("year  interest  principal  balance")
for y in range(1, n + 1):
    i = bal * r
    p = pay - i
    bal -= p
    tot += i
    print(f"{y:>4}  {i:>8,.2f}  {p:>9,.2f}  {abs(bal):>9,.2f}")
eq = sum((P - P / n * k) * r for k in range(n))
print(f"total interest: annuity {tot:,.2f}  equal principal {eq:,.2f}  bullet {P * r * n:,.2f}")
```

Output:

```text
annuity payment 25,045.65
year  interest  principal  balance
   1  8,000.00  17,045.65  82,954.35
   2  6,636.35  18,409.30  64,545.06
   3  5,163.60  19,882.04  44,663.02
   4  3,573.04  21,472.60  23,190.41
   5  1,855.23  23,190.41       0.00
total interest: annuity 25,228.23  equal principal 24,000.00  bullet 40,000.00
```

The chart splits each annuity payment of 25,045.65 into its interest and principal parts. The interest bar shrinks every year because the balance it is charged on shrinks.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#c8553d, #2a6f97"
---
xychart-beta
  title "Annuity loan: interest and principal per year"
  x-axis ["Year 1", "Year 2", "Year 3", "Year 4", "Year 5"]
  y-axis "Amount" 0 --> 26000
  bar [8000, 6636, 5164, 3573, 1855]
  bar [17046, 18409, 19882, 21473, 23190]
```

The bullet loan costs 40,000 in interest against about 24,000 to 25,000 for the amortizing ones, because the full 100,000 is outstanding for all five years. It is not a worse loan by definition: it suits a borrower who expects a large inflow at the end, such as the sale of a building, and needs low payments until then. The total cost of credit, including fees, is compared across loans with the APR (see [APR and APY](apr-and-apy.md)).

## Trade offs and when to use it

- **Loan or equity.** A loan keeps ownership with the existing owners and its interest is usually tax-deductible, but it must be repaid whatever happens, which raises the risk of [financial distress](../corporate-finance/financial-distress.md). Equity has no fixed repayment but gives away a share of future profits (see [debt](debt.md#debt-versus-equity)).
- **Term or revolving.** Finance a long-lived asset with a term loan that matches its life. Finance seasonal swings in [working capital](../corporate-finance/working-capital.md) with a revolving facility.
- **Fixed or variable.** Fixed gives certainty at a higher starting rate. Variable is cheaper when rates fall and dangerous for a borrower with thin margins when they rise.
- **Loan or bond.** Large companies can borrow from many investors through bonds, which usually means lighter covenants but public disclosure and issuance costs.

## Common mistakes

- **Comparing loans by the monthly payment.** A longer term lowers the payment and raises the total interest. Compare total cost and APR.
- **Comparing by the nominal rate.** Fees and insurance belong to the cost. Use the APR.
- **Ignoring covenants.** A profitable company can be in default on a ratio covenant after one bad quarter. Model the covenant ratios in a downside case before signing.
- **Matching a short loan to a long asset.** Funding a ten-year machine with a one-year credit line creates refinancing risk every year.
- **Treating every creditor as a lender.** Trade payables and accrued wages are also claims on the company and rank in insolvency.

## Practice

1. A 50,000 loan, 4 years, 6% a year, annual level payments. What is the payment?
2. Why is the interest in year 1 of the worked example the same, 8,000, for all three structures?
3. A borrower breaches a covenant requiring net debt below 3 times EBITDA, but has paid every installment. What kind of default is this, and what can the lender do?
4. Give one situation in which a bullet loan is a sensible choice.

### Answers

1. 50,000 × 0.06 / (1 - 1.06 ^ -4) ≈ 14,429.58.
2. In year 1 the whole principal is outstanding under every structure, and interest is the opening balance times the rate.
3. A technical default. The lender can usually accelerate the loan, and in practice often negotiates a waiver, a higher margin or new security.
4. When a large, predictable inflow arrives at maturity, such as the sale of a property or the end of a construction project, and cash during the term is tight.

## Further reading

- Investopedia. Loan: What It Is, How It Works, Types, and Tips on Getting One. [Link](https://www.investopedia.com/terms/l/loan.asp). Overview of loan terms and types.
- Investopedia. Creditor: Definition, Examples, and Rights. [Link](https://www.investopedia.com/terms/c/creditor.asp). Creditors, secured and unsecured claims, and their rights.
- Consumer Financial Protection Bureau. Ask CFPB: loans and credit. [Link](https://www.consumerfinance.gov/ask-cfpb/). Official US explanations of consumer loan terms and borrower rights.
- Brealey, R. A., Myers, S. C., Allen, F. et al. (2023). *Principles of Corporate Finance (14th ed.)*. McGraw Hill. Chapters on debt policy and the variety of corporate debt, including covenants and syndicated loans.
