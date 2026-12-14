# Corporate finance

How a company measures profit and cash, how much it is worth and which investments it should make. This subfield belongs to [Finance and investing](../README.md). It starts with the three financial statements and the time value of money, moves to the operating measures that managers and investors use (EBITDA, OpEx, CapEx, free cash flow), then to short-term financial health (working capital, liquidity, financial distress), and ends with valuation, capital budgeting (DCF, WACC, hurdle rate, NPV, IRR, payback period) and returning cash to shareholders (buybacks).

## Map of the subfield

The chain below shows how the notes depend on each other: statements supply the numbers, working capital and liquidity decide whether the company survives the short term, free cash flow is the input to valuation, and WACC sets the floor of the hurdle rate.

```mermaid
flowchart LR
  FS[Financial statements] --> E[EBITDA]
  FS --> O[OpEx]
  FS --> C[CapEx]
  FS --> WC[Working capital]
  WC --> L[Liquidity]
  L --> FD[Financial distress]
  E --> FCF[Free cash flow]
  C --> FCF
  TVM[Time value of money] --> DCF[DCF valuation]
  FCF --> DCF
  W[WACC] --> DCF
  W --> H[Hurdle rate]
  H --> NPV
  DCF --> NPV[NPV]
  NPV --> IRR[IRR]
  NPV --> PP[Payback period]
  NPV --> CB[Capital budgeting methods]
  IRR --> CB
  PP --> CB
```

## Notes in reading order

**Foundations**

1. [Financial statements](financial-statements.md): income statement, balance sheet and cash flow statement and how they connect.
2. [Time value of money](time-value-of-money.md): compounding, discounting and present value.

**Operating measures**

3. [EBITDA](ebitda.md): earnings before interest, taxes, depreciation and amortization, its uses and blind spots.
4. [Operating expenses (OpEx)](operating-expenses.md): day-to-day costs, the OpEx-first trend and operating leverage.
5. [Capital expenditure (CapEx)](capital-expenditure.md): investment in long-lived assets, depreciation and capital intensity.
6. [Free cash flow (FCF)](free-cash-flow.md): cash left after operating costs and investment, and why it matters more than profit.

**Liquidity and solvency**

7. [Working capital](working-capital.md): current assets and liabilities, net working capital and the cash conversion cycle.
8. [Liquidity](liquidity.md): liquid assets, accounting and market liquidity, liquidity versus solvency.
9. [Financial distress](financial-distress.md): warning signs, costs, priority of creditors and the Altman Z-score.

**Valuation and investment decisions**

10. [Discounted cash flow (DCF)](discounted-cash-flow.md): valuing a business from its future free cash flows.
11. [Weighted average cost of capital (WACC)](wacc.md): cost of equity, cost of debt and the tax shield.
12. [Hurdle rate](hurdle-rate.md): the minimum acceptable return, risk-adjusted rates and the preferred return in funds.
13. [Net present value (NPV)](net-present-value.md): the value an investment adds in today's money.
14. [Internal rate of return (IRR)](internal-rate-of-return.md): the break-even discount rate and its traps.
15. [Payback period](payback-period.md): how fast an investment returns its cost, simple and discounted.
16. [Capital budgeting methods](capital-budgeting-methods.md): payback, NPV, IRR and ROI compared, and how firms use them.

**Payout policy**

17. [Share buybacks](share-buybacks.md): methods, effects on per-share figures, when they add value and how they are regulated.

## How to use this subfield

Read notes 1 and 2 first even if you know accounting, because the rest assumes them. Then work through the examples in notes 10 to 15 with your own numbers in a spreadsheet. Business-level metrics for subscription companies are in [business metrics](../../business-and-management/business-metrics/README.md).

These notes are educational. They are not investment, tax or accounting advice.

## Navigation

- Back to [Finance and investing](../README.md).
