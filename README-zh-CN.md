# AllRatesToday 汇率 API

[English](./README.md) | 简体中文

**[AllRatesToday](https://allratestoday.com/zh/)** 是面向开发者的汇率 REST API：提供 160 多种货币的实时中间价、历史汇率，以及各国央行、税务和海关机关的官方汇率。返回 JSON，并提供 JavaScript/TypeScript、Python、PHP 和 React 官方 SDK。

- 官网：[allratestoday.com/zh](https://allratestoday.com/zh/)
- 免费 API 密钥：[注册](https://allratestoday.com/zh/register/)
- 文档：[API 文档](https://allratestoday.com/zh/docs/)

## 功能

- **实时汇率**：160 多种货币的市场中间价，不含零售点差
- **人民币汇率**：USD/CNY、EUR/CNY、HKD/CNY、JPY/CNY 等任意货币对
- **历史数据**：按日期或时间范围查询（付费套餐）
- **官方汇率**：中国人民银行中间价、中国海关计征汇率、欧洲央行、美联储等
- **免费套餐**：可查询最新汇率，无需信用卡

## 获取 API 密钥

在 [allratestoday.com/zh/register/](https://allratestoday.com/zh/register/) 注册即可获取免费 API 密钥，无需信用卡。

## 快速开始

查询美元兑人民币汇率：

```bash
curl "https://allratestoday.com/api/v1/rates?source=USD&target=CNY" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

`target` 可用逗号分隔多个货币，例如 `target=CNY,HKD,JPY`。

### JavaScript / TypeScript

```bash
npm install @allratestoday/sdk
```

```typescript
import AllRatesToday from '@allratestoday/sdk';

const client = new AllRatesToday({ apiKey: 'art_live_...' });

const rate = await client.getRate('USD', 'CNY');
console.log(`1 USD = ${rate.rate} CNY`);

// 金额换算
const result = await client.convert('USD', 'CNY', 100);
console.log(`100 美元 = ${result.result} 元`);

// 历史汇率（付费套餐）
const history = await client.getHistoricalRates('USD', 'CNY', '30d');
```

### Python

```bash
pip install allratestoday
```

```python
from allratestoday import AllRatesToday

client = AllRatesToday(api_key="art_live_...")

rate = client.get_rate("USD", "CNY")  # 返回汇率对象列表
print(f"1 USD = {rate[0]['rate']} CNY")

result = client.convert("USD", "CNY", 100)
print(f"100 美元 = {result['result']} 元")
```

### PHP

```bash
composer require allratestoday/sdk
```

```php
use AllRatesToday\AllRatesToday;

$client = new AllRatesToday('art_live_...');
$rate = $client->getRate('USD', 'CNY'); // 返回汇率对象列表
echo "1 USD = {$rate[0]['rate']} CNY";
```

React 组件的用法见[英文 README](./README.md#react)。

## API 端点

| 方法 | 端点 | 说明 |
|---|---|---|
| GET | `/api/v1/rates` | 汇率查询，支持多个目标货币；历史查询（`time`、`from`/`to`）需要付费套餐 |
| GET | `/api/v1/symbols` | 支持的货币列表 |
| GET | `/api/rate` | 单一货币对查询 |
| GET | `/api/historical-rates` | 历史汇率与时间序列（付费套餐） |

## 错误码

| 状态码 | 含义 |
|---|---|
| 400 | 参数缺失或无效 |
| 401 | API 密钥缺失或无效 |
| 403 | 当前套餐不包含该功能（例如历史汇率） |
| 429 | 超出速率限制或套餐配额 |
| 500 / 503 | 服务器错误或服务暂时不可用 |

## 该用哪种汇率？

商品标价、金额换算用**实时中间价**；报税、报关、审计和记账通常要求使用**官方汇率**，请使用[央行官方汇率 API](https://allratestoday.com/zh/central-bank-rates-api/)或[税务与海关汇率 API](https://allratestoday.com/zh/tax-authority-rates-api/)。两者可能相差较大，请按用途选择。

## 相关链接

- [AllRatesToday 中文官网](https://allratestoday.com/zh/)
- [汇率 API](https://allratestoday.com/zh/exchange-rate-api/) · [API 文档](https://allratestoday.com/zh/docs/) · [套餐与价格](https://allratestoday.com/zh/pricing/)
- [央行官方汇率 API](https://allratestoday.com/zh/central-bank-rates-api/) · [中国人民银行人民币汇率中间价](https://allratestoday.com/zh/central-bank-rates-api/pboc/) · [国家外汇管理局折算率](https://allratestoday.com/zh/central-bank-rates-api/safe/)
- [税务与海关汇率 API](https://allratestoday.com/zh/tax-authority-rates-api/) · [中国海关计征汇率](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)
- [中国内地银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/cn/) · [香港银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/hk/)

## 许可证

MIT，见 [LICENSE](LICENSE)。
