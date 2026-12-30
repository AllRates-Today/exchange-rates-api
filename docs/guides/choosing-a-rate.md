# Choosing the right rate

One currency pair can have several correct rates on the same day. The question that decides is who has to accept the number.

## Mid-market

The midpoint between buy and sell prices in the wholesale market. It moves all day. Use it for anything a person looks at: a price in the shopper's currency, a portfolio value, a chart. Nobody can buy at this rate, so don't promise it as a payment rate.

## Official

The rate an institution sets for a day, week, month or quarter. Once released it does not move. Use it when a rule names the source, for example an ECB reference rate on an invoice or an HMRC monthly rate on a customs entry.

Two things to check:

- **Date.** Most central banks release on business days only. A Sunday invoice normally takes the previous release. Store the `rate_date` from the response, not the date you asked for.
- **Direction.** Some sources quote foreign currency per unit of home currency, others the reverse. Some quote per 100 units.

## Commercial bank

The rate a bank gives its customers, with separate buy and sell sides. Use it when you want to know what a transfer or a cash exchange will cost.

## Quick rule

- Showing a price: mid-market.
- Filing something: official, from the authority the rule names.
- Paying someone: the bank's own rate.
