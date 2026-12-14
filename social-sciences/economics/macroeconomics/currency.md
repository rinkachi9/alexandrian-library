# Currency

## Summary

A currency is the form in which money circulates in an economy: notes, coins and bank balances denominated in a unit such as the euro, the US dollar or the Polish zloty. Almost all currencies today are fiat money, issued by a central bank and by commercial banks and backed by law and trust, not by a commodity. Each currency has a price in every other currency, the exchange rate, and the regime that governs that price ranges from a free float to a hard peg. For a business or an investor this means currency risk: a profit earned in one currency can shrink or grow when it is converted into another.

*This note is educational. It is not investment advice.*

## Prerequisites

- [Gross domestic product](gross-domestic-product.md), for the idea of an economy measured in a unit of account.
- Trading currencies as an asset (pairs, pips, leverage) is covered in [foreign exchange](../../../applied-sciences/finance-and-investing/financial-instruments/foreign-exchange.md). This note explains what a currency is and why its value matters outside trading.

## Core concepts

### Definition

*Money* is anything generally accepted as payment. It has three functions: a *medium of exchange* (used to buy things), a *unit of account* (prices are quoted in it) and a *store of value* (it keeps purchasing power over time). A *currency* is a specific system of money in use in a country or area, with a name, a unit and a legal status. Every currency is money, but not every form of money is a currency: a gold bar or a bank deposit in a foreign bank is money in a wider sense.

### Analogy

A currency is like the scoring system of a game shared by millions of players. Points only matter because everyone agrees to accept them, and the scorekeeper (the central bank) decides how many new points enter the game. The analogy breaks in two places: players can switch to another game's points (capital flows to another currency), and the scorekeeper is not the only one who creates points, because commercial banks create most of them when they lend.

### Forms of money

| Form | Backing | Example |
| --- | --- | --- |
| Commodity money | The item itself has value | Gold and silver coins |
| Representative money | A claim on a commodity held in reserve | Notes convertible into gold under the gold standard |
| Fiat money | Legal tender laws and trust in the issuer | Euro, dollar, zloty since the end of Bretton Woods convertibility in 1971 |
| Central bank digital currency (CBDC) | A digital liability of the central bank held by the public | Pilots and studies, such as the digital euro preparation phase of the European Central Bank |

### Who creates a currency

Two kinds of institution create it. The central bank issues *central bank money*: banknotes and the reserves that commercial banks hold at it. Commercial banks create *commercial bank money*: when a bank grants a loan it credits the borrower's account, and that deposit is new money (McLeay, Radia and Thomas, 2014). Deposits make up most of the money that households and firms use. The central bank steers the whole system mainly through the interest rate it sets, which is the subject of the planned note on monetary policy and central banks.

```mermaid
flowchart LR
  CB[Central bank] -->|issues| N[Banknotes and coins]
  CB -->|issues| R[Bank reserves]
  R --> B[Commercial banks]
  B -->|lend, creating| D[Deposits]
  N --> P[Households and firms]
  D --> P
  CB -.->|policy rate steers| B
```

The diagram shows the two layers: central bank money at the top, and the deposits that banks create when they lend, which households and firms use day to day.

### Codes and units

Currencies are identified by ISO 4217 codes: three letters (EUR, USD, PLN, JPY) and a three digit number (978, 840, 985, 392). The standard also fixes the *minor unit*, the number of decimal places used in accounting: two for EUR and PLN, zero for JPY and three for the Kuwaiti dinar (KWD). Software that stores amounts must respect the minor unit, or a yen price is shown as one hundred times too small.

### Exchange rate regimes

The *exchange rate* is the price of one currency in another. The IMF classifies regimes by how much the authorities manage that price.

| Regime | How it works | Example |
| --- | --- | --- |
| Free float | The market sets the rate, and the central bank intervenes rarely | US dollar; Polish zloty since April 2000 |
| Managed float | The rate floats, and the central bank smooths large moves | Many emerging market currencies |
| Peg within a band | The rate is held near a central value | Danish krone in ERM II, central rate 7.46038 per euro with a 2.25% band |
| Currency board | Every unit issued is backed by a reserve currency at a fixed rate by law | Hong Kong dollar, convertible within 7.75 to 7.85 per US dollar |
| Currency union | Several countries share one currency and one central bank | Euro area |

A fixed rate removes currency risk for trade with the anchor country, and in exchange the country gives up an independent interest rate policy, because the rate must defend the peg. A float keeps policy independence, and in exchange the rate absorbs shocks, so it can move by 10% or more in a year.

### Reserve currencies

A *reserve currency* is held by central banks as part of their foreign exchange reserves and used to price trade and commodities. The US dollar has the largest share by a wide margin, followed by the euro, with the yen, the pound and others far behind. The IMF publishes the shares each quarter in its Currency Composition of Official Foreign Exchange Reserves (COFER) data, which is the source to check for current figures.

### Currency risk

*Currency risk* (exchange rate risk) is the chance that a change in exchange rates changes the value of cash flows, assets or liabilities. A business faces three kinds of exposure:

- **Transaction exposure.** A contract fixed in a foreign currency is settled later at an unknown rate. A Polish exporter who invoices 100,000 EUR payable in 60 days receives fewer zlotys if the euro weakens.
- **Translation exposure.** A group with a foreign subsidiary translates its accounts into the reporting currency, so its reported equity and profit move with the rate even when nothing changes on the ground.
- **Economic exposure.** Over years, a stronger home currency makes the firm's products more expensive abroad and imports cheaper at home, which changes its competitive position.

Under IAS 21, each entity measures its transactions in its *functional currency*, the currency of the economy in which it mainly operates. A group may then present its statements in a different *presentation currency*, and the translation differences go to other comprehensive income in equity.

For an investor who buys a foreign asset, the return in the home currency combines both moves:

```text
home return = (1 + local return) x (1 + change in the foreign currency against the home currency) - 1
```

## Worked example

A Polish investor buys a US stock that rises 10% in dollars over a year. The script computes the return in zlotys for four moves of the dollar against the zloty.

```python
# Python 3.12. Return of a foreign stock in the investor's home currency.
local_return = 0.10          # the stock rises 10% in USD
scenarios = {"USD +5% vs PLN": 0.05, "USD unchanged": 0.0, "USD -5% vs PLN": -0.05, "USD -12% vs PLN": -0.12}
for name, fx in scenarios.items():
    home = (1 + local_return) * (1 + fx) - 1
    print(f"{name:16s} home return {home:6.1%}")
```

Output:

```text
USD +5% vs PLN   home return  15.5%
USD unchanged    home return  10.0%
USD -5% vs PLN   home return   4.5%
USD -12% vs PLN  home return  -3.2%
```

The same 10% gain in dollars becomes anything from a 15.5% gain to a 3.2% loss in zlotys. The chart shows the four results.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a6f97, #c8553d, #7a9e3a"
---
xychart-beta
  title "Return in PLN of a stock up 10% in USD"
  x-axis ["USD +5%", "USD 0%", "USD -5%", "USD -12%"]
  y-axis "Return in PLN (%)" -5 --> 20
  bar [15.5, 10.0, 4.5, -3.2]
```

The figures are invented for illustration. A hedged share class of a fund or a forward contract removes most of the currency effect at a cost close to the difference in interest rates between the two currencies.

## Trade offs and when to use it

Holding assets in several currencies diversifies against a crisis in the home currency, and it adds volatility in the short run. Hedging makes sense for a known future payment, such as an import invoice or a liability in a foreign currency. For long-term equity investors the case for hedging is weaker, because currency moves partly offset over long horizons, and hedging has a cost. Borrowing in a foreign currency to get a lower interest rate replaces interest rate risk with currency risk: Polish households with Swiss franc mortgages saw their debt in zlotys jump when the franc strengthened sharply in January 2015.

## Common mistakes

- **Adding the two returns.** Adding 10% and -12% gives -2%, while the correct figure is -3.2%. Multiply, do not add, when moves are large.
- **Matching income and debt in different currencies.** Earn in one currency and owe in another only with a hedge or a large buffer.
- **Reading a nominal exchange rate as a price level.** A rate of 4 zlotys per dollar does not mean goods are four times cheaper in the US. Compare purchasing power instead.
- **Ignoring the minor unit in software.** Store amounts as integers in minor units and keep the currency code with every amount.

## Practice

1. Name the three functions of money and say which one inflation damages most directly.
2. A euro area fund rises 6% in euros while the euro falls 4% against the zloty. What is the return in zlotys?
3. What does a country give up when it pegs its currency to another?
4. An exporter's foreign subsidiary reports the same profit in local currency as last year, but the group's reported profit fell. Which exposure explains this?

### Answers

1. Medium of exchange, unit of account and store of value. Inflation erodes the store of value.
2. 1.06 × 0.96 - 1 = 1.76%.
3. An independent interest rate policy, because rates must be set to defend the peg.
4. Translation exposure: the subsidiary's profit was translated at a weaker rate.

## Further reading

- McLeay, M., Radia, A. and Thomas, R. (2014). Money creation in the modern economy. Bank of England Quarterly Bulletin, 2014 Q1. [Link](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy). Explains why commercial bank lending creates most money.
- International Organization for Standardization. ISO 4217 Currency codes. [Link](https://www.iso.org/iso-4217-currency-codes.html). The list of codes and minor units.
- International Monetary Fund. Currency Composition of Official Foreign Exchange Reserves (COFER). [Link](https://data.imf.org/en/datasets/IMF.STA:COFER). Quarterly shares of reserve currencies.
- International Monetary Fund. Annual Report on Exchange Arrangements and Exchange Restrictions (AREAER). [Link](https://www.imf.org/en/Publications/Annual-Report-on-Exchange-Arrangements-and-Exchange-Restrictions). The official classification of exchange rate regimes by country.
- IFRS Foundation. IAS 21 The Effects of Changes in Foreign Exchange Rates. [Link](https://www.ifrs.org/issued-standards/list-of-standards/ias-21-the-effects-of-changes-in-foreign-exchange-rates/). Functional and presentation currency rules.
- Investopedia. Currency: What It Is, How It Works, and How It Relates to Money. [Link](https://www.investopedia.com/terms/c/currency.asp). A short overview of the vocabulary.
