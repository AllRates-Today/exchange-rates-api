# AllRatesToday developer docs

[AllRatesToday](https://allratestoday.com/) is a REST API for currency exchange rates. It serves three kinds of rate, and most integration bugs come from mixing them up:

| Kind of rate | Use it for | Start here |
|---|---|---|
| Real-time mid-market, 160+ currencies | Price display, checkout, dashboards | [JavaScript](sdk/javascript.md), [Python](sdk/python.md), [PHP](sdk/php.md) |
| Official central bank and tax authority rates | Invoices, VAT, customs, month-end | [Python](sdk/central-bank-python.md), [JavaScript](sdk/central-bank-javascript.md) |
| Commercial bank buy and sell boards | Comparing what banks actually charge | [Bank exchange rate API](https://allratestoday.com/bank-exchange-rate-api/) |

Not sure which one you need? Read [Choosing the right rate](guides/choosing-a-rate.md). Looking for a specific central bank? See [Central bank codes](guides/central-bank-codes.md).

## First request

Get a [free API key](https://allratestoday.com/register), then:

```bash
curl "https://allratestoday.com/api/v1/rates?source=USD&target=EUR,GBP" \
  -H "Authorization: Bearer art_live_your_key"
```

The response is an array with one object per target: `rate`, `source`, `target` and `time`.

## More

- [Endpoint reference](https://allratestoday.com/docs/) and [OpenAPI file](https://allratestoday.com/openapi.json)
- [Source code on GitHub](https://github.com/AllRates-Today/exchange-rates-api)
- [Service status](https://allratestoday.com/status)
