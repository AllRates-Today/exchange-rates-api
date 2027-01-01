# AllRatesToday — Exchange Rates API

English | [简体中文](./README-zh-CN.md)

[![Powered by AllRatesToday](https://img.shields.io/badge/Powered%20by-AllRatesToday-orange.svg)](https://allratestoday.com)

**[AllRatesToday](https://allratestoday.com/)** is a free, fast, and reliable REST API for real-time and historical currency exchange rates. Mid-market rates with no retail spread.

- Website: [allratestoday.com](https://allratestoday.com/)
- Free API key: [allratestoday.com/register](https://allratestoday.com/register/)
- Docs: [allratestoday.com/docs](https://allratestoday.com/docs/)
- Overview: [Exchange Rate API](https://allratestoday.com/exchange-rate-api/) · [Currency API](https://allratestoday.com/currency-api/)

[![API Status](https://img.shields.io/badge/API-Online-brightgreen)](https://allratestoday.com/status)
[![Tests](https://github.com/AllRates-Today/exchange-rates-api/actions/workflows/test.yml/badge.svg)](https://github.com/AllRates-Today/exchange-rates-api/actions/workflows/test.yml)
[![codecov](https://codecov.io/gh/AllRates-Today/exchange-rates-api/branch/main/graph/badge.svg)](https://codecov.io/gh/AllRates-Today/exchange-rates-api)
[![Known Vulnerabilities](https://snyk.io/test/github/AllRates-Today/exchange-rates-api/badge.svg)](https://snyk.io/test/github/AllRates-Today/exchange-rates-api)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/@allratestoday/sdk)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://badges.frapsoft.com/typescript/code/typescript.svg?v=101)](https://www.typescriptlang.org/)
[![npm](https://img.shields.io/npm/v/@allratestoday/sdk?label=npm&color=cb3837)](https://www.npmjs.com/package/@allratestoday/sdk)
[![PyPI](https://img.shields.io/pypi/v/allratestoday?label=PyPI&color=3775a9)](https://pypi.org/project/allratestoday/)
[![Packagist](https://img.shields.io/packagist/v/allratestoday/sdk?label=Packagist&color=f28d1a)](https://packagist.org/packages/allratestoday/sdk)

## 🚀 Features

- ⚡ **Real-time rates** — Live mid-market exchange rates updated on every request
- 🌍 **160+ currencies** — Major, emerging market, and popular currencies
- 📅 **Historical data** — Access historical rates with flexible date ranges (1d/7d/30d/1y) on paid plans
- 📦 **Official SDKs** — JavaScript/TypeScript, Python, PHP, and React
- 🆓 **Free tier** — Get started at no cost (latest rates; history is on paid plans)
- 🛡️ **Fast & reliable** — Powered by Cloudflare's global edge network
- 💹 **Mid-market rates** — no retail spread baked in

## 📦 Official SDKs

### JavaScript / TypeScript

```bash
npm install @allratestoday/sdk
```

```typescript
import AllRatesToday from '@allratestoday/sdk';

// An API key is required (free at https://allratestoday.com/register)
const client = new AllRatesToday({ apiKey: 'art_live_...' });
const rate = await client.getRate('USD', 'EUR');
console.log(`1 USD = ${rate.rate} EUR`);

// Convert amount
const result = await client.convert('USD', 'EUR', 100);
console.log(`$100 = €${result.result}`);

// Historical data (paid plans; free and trial keys get 403 historical_requires_paid_plan)
const history = await client.getHistoricalRates('USD', 'EUR', '30d');
```

### Python

```bash
pip install allratestoday
```

```python
from allratestoday import AllRatesToday

# An API key is required (free at https://allratestoday.com/register)
client = AllRatesToday(api_key="art_live_...")
rate = client.get_rate("USD", "EUR")  # returns a list of rate objects
print(f"1 USD = {rate[0]['rate']} EUR")

# Convert amount
result = client.convert("USD", "EUR", 100)
print(f"$100 = €{result['result']}")

# Historical data (paid plans; free and trial keys get 403 historical_requires_paid_plan):
# {"source", "target", "data": [{"date", "rate", "timestamp"}, ...]}
history = client.get_historical_rates("USD", "EUR", "30d")
```

### PHP

```bash
composer require allratestoday/sdk
```

```php
use AllRatesToday\AllRatesToday;

// An API key is required (free at https://allratestoday.com/register)
$client = new AllRatesToday('art_live_...');
$rate = $client->getRate('USD', 'EUR'); // returns a list of rate objects
echo "1 USD = {$rate[0]['rate']} EUR";

// Convert amount
$result = $client->convert('USD', 'EUR', 100);
echo "$100 = €{$result['result']}";

// Historical data (paid plans; free and trial keys get 403 historical_requires_paid_plan)
$history = $client->getHistoricalRates('USD', 'EUR', '30d');
```

### React

```bash
npm install react-currency-localizer-realtime
```

```tsx
import { LocalizedPrice } from 'react-currency-localizer-realtime';

// Automatically detects the visitor's currency. No API key needed:
// keyless mode uses free daily ECB rates (~30 currencies) and renders a
// "Rates by AllRatesToday" link. Pass apiKey for real-time + 160 currencies.
function PricingCard() {
  return (
    <div>
      <h3>Pro Plan</h3>
      <LocalizedPrice basePrice={19.99} baseCurrency="USD" />
    </div>
  );
}
```

```tsx
import { useCurrencyConverter } from 'react-currency-localizer-realtime';

// Hook-based API for full control
function ProductPrice({ price }: { price: number }) {
  const { convertedPrice, localCurrency, isLoading } = useCurrencyConverter({
    basePrice: price,
    baseCurrency: 'USD',
    apiKey: 'art_live_...',
  });

  if (isLoading) return <span>Loading...</span>;

  return (
    <span>
      {new Intl.NumberFormat(undefined, {
        style: 'currency',
        currency: localCurrency || 'USD',
      }).format(convertedPrice || price)}
    </span>
  );
}
```

```tsx
import { useCurrencyLocalizer } from 'react-currency-localizer-realtime';

// Batch conversion for product lists
function ProductList({ products }) {
  const { convertAndFormat, isReady } = useCurrencyLocalizer({
    baseCurrency: 'USD',
    apiKey: 'art_live_...',
  });

  return (
    <ul>
      {products.map(p => (
        <li key={p.id}>{p.name}: {isReady ? convertAndFormat(p.price) : '...'}</li>
      ))}
    </ul>
  );
}
```

## 🏁 Quick Start (No SDK)

```bash
curl "https://allratestoday.com/api/v1/rates?source=USD&target=EUR" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Get your free API key at [allratestoday.com/register](https://allratestoday.com/register).

## 📚 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/v1/rates` | Yes | Exchange rates (supports comma-separated targets; `time` / `from`/`to` history needs a paid plan) |
| GET | `/api/v1/symbols` | No | List all supported currencies |
| GET | `/api/rate` | Yes | Simple pair rate lookup |
| GET | `/api/historical-rates` | Paid plan | Historical rate data & time series |

## 🌍 Supported Currencies

160+ currencies including:

**Major:** USD, EUR, GBP, JPY, CHF, CAD, AUD, NZD

**Popular:** INR, CNY, BRL, MXN, TRY, ZAR, SGD, HKD, KRW, THB, PHP, PKR, BDT, LKR, NGN, GHS, KES, AED, SAR, EGP, and more

## 🛡️ Error Handling

| Code | Description |
|------|-------------|
| 400 | Bad request — missing or invalid parameters |
| 401 | Missing or invalid API key |
| 429 | Rate limit or monthly quota exceeded |
| 500 | Internal server error |
| 503 | Service temporarily unavailable |

## 📄 API Specifications

For the complete technical reference, download the **AllRatesToday Currency Data API Specifications** document:

- **[Download PDF](docs/AllRatesToday-API-Specifications.pdf)** — Full 32-page API specification (endpoints, parameters, responses, error codes, SDKs)
- **[View Online](https://allratestoday.com/api-specifications)** — Browse the specification on our website

## 🔗 Links

- **Keyless endpoints, no sign-up:** [free-exchange-rate-api](https://github.com/AllRates-Today/free-exchange-rate-api) — open central-bank tables, drop-ins for Frankfurter, Fixer, exchangeratesapi and exchangerate.host
- **Website:** [allratestoday.com](https://allratestoday.com)
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- **API Specs:** [allratestoday.com/api-specifications](https://allratestoday.com/api-specifications)
- **Exchange Rate API overview:** [allratestoday.com/exchange-rate-api](https://allratestoday.com/exchange-rate-api/)
- **API Docs:** [allratestoday.com/docs](https://allratestoday.com/docs)
- **Developer Guide:** [allratestoday.com/developers](https://allratestoday.com/developers)
- **Status:** [allratestoday.com/status](https://allratestoday.com/status)
- **Postman:** [allratestoday.com/postman](https://allratestoday.com/postman/)
- **SwaggerHub:** [OpenAPI reference](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- **Bump.sh:** [OpenAPI reference + changelog](https://bump.sh/allratestoday/doc/allratestoday-api)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- **Support:** [allratestoday.com/contact](https://allratestoday.com/contact)
- **Register (Free):** [allratestoday.com/register](https://allratestoday.com/register)
- **Dashboard:** [allratestoday.com/profile](https://allratestoday.com/profile)

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

<sub>AllRatesToday is a trading name of ALLRATESTODAY LIMITED, registered in England and Wales, company number 17660007.</sub>
