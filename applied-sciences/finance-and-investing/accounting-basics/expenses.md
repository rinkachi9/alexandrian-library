# Expenses

## Summary

An expense is the cost of resources used up to earn revenue in a period, such as wages for the work done this month or the electricity consumed. It reduces profit and equity. An expense is not the same as a cash payment: under accrual accounting it is recorded when the resource is used, which can be before or after the money leaves. Wage expense is the usual example: wages earned in December are a December expense even if they are paid in January. Expenses are grouped by nature (what was used) or by function (what it was used for), and split into operating and non-operating.

*This note is educational. It is not accounting or tax advice.*

## Prerequisites

- [Accrual and cash accounting](accrual-and-cash-accounting.md).
- [Accounting equation](accounting-equation.md).

## Core concepts

### Definition

The IFRS Conceptual Framework (2018) defines *expenses* as decreases in assets, or increases in liabilities, that result in decreases in equity, other than those relating to distributions to holders of equity claims. In plain terms: something of value is used up or an obligation arises, the owners are poorer as a result, and the cause is not a dividend.

### Related terms that are not expenses

| Term | Meaning | Example |
| --- | --- | --- |
| Expense | Resource used up in the period, reduces profit | December wages, rent for March |
| Cost | Amount paid or given up to acquire something; becomes an expense when used | Inventory costs 100 and becomes cost of goods sold when sold |
| Expenditure | Any outflow or commitment to spend, including on assets | Buying a machine is [capital expenditure](../corporate-finance/capital-expenditure.md), expensed later as depreciation |
| Cash payment | Money leaving the bank account | Paying December wages on 5 January |
| Liability | Obligation still to be paid | Wages payable at 31 December (see [liabilities](liabilities.md)) |
| Dividend | Distribution to owners, reduces equity but is not an expense | See [dividends](../financial-instruments/dividends.md) |

### Analogy

An expense is the fuel burnt on a trip. Buying fuel and filling the tank is a cost that sits in the tank (an asset). Burning it on the trip is the expense of that trip. Paying with a card whose bill arrives next month is a cash payment at a third moment. The analogy breaks for services such as wages or rent, which cannot be stored: they are used up as they are received, so the cost and the expense coincide.

### Recognition

Under accrual accounting an expense is recognized when the resource is used, in the same period as the revenue it helps to earn (the *matching* principle). Three patterns follow.

```mermaid
flowchart LR
  U[Resource used in period] --> X[Expense in this period]
  P1[Paid before use] --> PR[Prepaid asset] --> X
  P2[Paid in the same period] --> X
  P3[Paid after use] --> X
  X --> AC[Accrued liability until paid]
```

The diagram shows that the timing of the payment only decides whether a prepaid asset or an accrued liability exists in between. The expense lands in the period of use in every case. Long-lived assets are expensed gradually through depreciation and amortization (see [assets](assets.md)).

### Classification

IAS 1 requires the income statement to analyze expenses either by nature or by function, whichever is more reliable and relevant. Companies that present by function must also disclose depreciation and employee costs by nature in the notes.

| By nature (what was used) | By function (what it was used for) |
| --- | --- |
| Raw materials and consumables | Cost of goods sold (cost of sales) |
| Employee benefits (wages, payroll taxes, pensions) | Selling and distribution expenses |
| Depreciation and amortization | General and administrative expenses |
| External services, rent, energy | Research and development |

The Polish Accounting Act calls the two formats *wariant porównawczy* (by nature) and *wariant kalkulacyjny* (by function).

A second split separates *operating expenses*, the costs of running the core business, from *non-operating expenses* such as interest, losses on the sale of assets, currency losses and impairment of investments. Income tax is shown last. How operating expenses behave and how they create operating leverage is in [operating expenses (OpEx)](../corporate-finance/operating-expenses.md).

### Wage expense

*Wage expense* is the cost of employee work in a period: gross wages earned by employees plus the employer's own payroll costs (social security and similar contributions). Two details matter.

- **Withholdings are not an extra expense.** Income tax and employee contributions deducted from gross pay are part of gross wages. The employer only passes them to the state and owes them as a liability until paid.
- **Wages earned but unpaid at the period end are accrued.** The expense goes into the period of the work and the unpaid amount sits in wages payable.

Wages are usually the largest expense in service companies, and in the income statement by nature they appear as one line, employee benefits.

### Household expenses

A household uses the same word in a cash sense: what is spent in a month. Budgets split expenses into *fixed* (rent, loan payments, subscriptions), *variable* (food, fuel) and *irregular* (car repairs, annual insurance), see [budgeting](../personal-finance/budgeting.md). Irregular expenses are the household version of accruals: putting aside one twelfth of the annual insurance every month matches the cost to the months it covers.

## Worked example

A company pays the wages earned in a month on the 5th of the next month, together with the payroll taxes and contributions for that month. Employer contributions are assumed to be 20% of gross wages (the real rate depends on the country). Gross wages were 30,000 in December and January, 33,000 in February after a raise and 36,000 in March because of overtime.

Journal entries for December, with withholdings of 7,500 deducted from employees' gross pay:

```text
31 Dec  Dr Wage expense                    30,000
        Dr Employer payroll tax expense     6,000
            Cr Wages payable (net pay)              22,500
            Cr Withholdings payable                  7,500
            Cr Employer contributions payable        6,000
 5 Jan  Dr Wages payable                   22,500
        Dr Withholdings payable             7,500
        Dr Employer contributions payable   6,000
            Cr Cash                                 36,000
```

December's income statement shows 36,000 of expense and no cash paid. The same pattern runs every month:

```python
# Python 3.12. Wage expense on the accrual basis versus cash paid.
# Wages earned in a month are paid on the 5th of the next month, together with
# the payroll taxes and contributions for that month. Employer cost 20% (assumed).
gross = {"Dec": 30_000, "Jan": 30_000, "Feb": 33_000, "Mar": 36_000}
rate = 0.20
months = list(gross)
for prev, m in zip(months, months[1:]):
    expense = gross[m] * (1 + rate)
    cash = gross[prev] * (1 + rate)
    print(f"{m}: expense {expense:,.0f} cash paid {cash:,.0f}")
print(f"liability at end of Mar: {gross['Mar'] * (1 + rate):,.0f}")
```

Output:

```text
Jan: expense 36,000 cash paid 36,000
Feb: expense 39,600 cash paid 36,000
Mar: expense 43,200 cash paid 39,600
liability at end of Mar: 43,200
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Wage expense (first bar) and cash paid (second bar)"
  x-axis ["Jan", "Feb", "Mar"]
  y-axis "Amount" 0 --> 45000
  bar [36000, 39600, 43200]
  bar [36000, 36000, 39600]
```

When wages rise, the expense leads the cash by one month. The quarter shows 118,800 of wage expense against 111,600 paid, and the difference of 7,200 is the growth of the wages payable liability.

## Trade offs and when to use it

Accrual expenses show the true cost of a period and make months comparable, which is why companies report on that basis. The cost is complexity and judgment: accruals, useful lives and provisions are estimates, and moving a cost between periods or between expense and asset (capitalizing it) changes reported profit. Cash spent is harder to manipulate, so read expenses together with the [cash flow statement](cash-flow-statement.md). For a household, the cash view is usually enough, with a sinking fund for irregular costs.

## Common mistakes

- **Treating a cash payment as the expense.** Paying a year of insurance in January does not make January expensive: it creates a prepaid asset.
- **Expensing an asset purchase, or capitalizing a running cost.** Both distort profit, see [capital expenditure](../corporate-finance/capital-expenditure.md).
- **Counting withholdings twice.** Employee income tax and contributions are inside gross wages. Only the employer's contributions add to the cost.
- **Forgetting the accrual at period end.** Wages, interest and utilities used but not billed must still be recorded.
- **Calling a dividend an expense.** It is a distribution to owners and does not reduce profit.

## Practice

1. A company pays 12,000 on 1 October for a year of rent. What is the rent expense for October to December, and what is on the balance sheet on 31 December?
2. Gross wages 50,000, withholdings 11,000, employer contributions 10,000. What is the total wage-related expense and the net pay to employees?
3. Is a loss on selling old equipment an operating or a non-operating expense in most presentations?
4. Classify depreciation of office computers by nature and by function.

### Answers

1. Expense 3,000; prepaid rent of 9,000 as an asset.
2. Expense 60,000; net pay 39,000.
3. Non-operating, because it does not come from the core business.
4. By nature: depreciation. By function: general and administrative expenses.

## Further reading

- IFRS Foundation (2018). Conceptual Framework for Financial Reporting. [Link](https://www.ifrs.org/issued-standards/list-of-standards/conceptual-framework/). The official definition of income and expenses.
- IFRS Foundation. IAS 1 Presentation of Financial Statements. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-1-presentation-of-financial-statements/). The by-nature and by-function analysis of expenses.
- IFRS Foundation. IAS 19 Employee Benefits. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-19-employee-benefits/). Recognition of wages and other short-term employee benefits.
- Investopedia. Expense: definition, types and how expenses are recorded. [Link](https://www.investopedia.com/terms/e/expense.asp). A short overview with US terminology.
- Investopedia. Wage expense: definition and accounting. [Link](https://www.investopedia.com/terms/w/wage-expense.asp). Wage expense versus wages payable.
- Ustawa o rachunkowości (Polish Accounting Act), Annex 1. [Link](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU19941210591). The two Polish formats of the profit and loss account.
