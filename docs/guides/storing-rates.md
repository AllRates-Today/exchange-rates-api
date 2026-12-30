# Storing rates with your records

If you convert an amount and save only the result, you can't explain it a year later. Save four things next to every converted amount.

| Field | Example | Why |
|---|---|---|
| `rate` | `1.0662` | The number you used, at full precision |
| `rate_date` | `2026-12-29` | The day the rate belongs to, which may be earlier than the transaction |
| `rate_source` | `ecb` | Lets someone else look it up |
| `derived` | `false` | Whether the source released this pair, or it was calculated from two others |

```sql
CREATE TABLE converted_amount (
  id              BIGINT PRIMARY KEY,
  amount          NUMERIC(18, 4) NOT NULL,
  currency        CHAR(3)        NOT NULL,
  base_amount     NUMERIC(18, 4) NOT NULL,
  base_currency   CHAR(3)        NOT NULL,
  rate            NUMERIC(20, 10) NOT NULL,
  rate_date       DATE           NOT NULL,
  rate_source     VARCHAR(20)    NOT NULL,
  derived         BOOLEAN        NOT NULL DEFAULT FALSE
);
```

Use a decimal type, never a float. Round the converted amount, not the rate: rounding `0.0067` to two decimals gives `0.01`, which overstates the amount by about 49%.
