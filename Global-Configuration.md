# Global Configuration (`PriceConfig`)

> **Source:** `src/main/java/by/baykulbackend/database/dao/finance/PriceConfig.java`  
> **Table:** `public.price_config`

---

## Overview

There is exactly **one active `PriceConfig` row** in the database at any given time. It acts as the master control panel for the entire price engine. If no row exists, the system boots with hardcoded defaults (see below).

---

## Fields

| Column | Java field | Type | Nullable | Default (code) | Description |
|--------|-----------|------|----------|----------------|-------------|
| `id` | `id` | `UUID` | No | auto-generated | Primary key |
| `created_ts` | `createdTs` | `LocalDateTime` | Yes | `@CreationTimestamp` | Creation timestamp |
| `updated_ts` | `updatedTs` | `LocalDateTime` | Yes | `@UpdateTimestamp` | Last update timestamp |
| `markup_percentage` | `markupPercentage` | `NUMERIC` | No | `0.10` | Global markup rate (e.g. `0.10` = 10%) |
| `currency` | `currency` | `VARCHAR` | No | `RUB` | System currency — the denomination of all final prices and user balances |
| `delivery_currency` | `deliveryCurrency` | `VARCHAR` | Yes | `null` (falls back to `currency`) | Currency in which delivery thresholds are expressed |
| `rounding_scale` | `roundingScale` | `INTEGER` | Yes | `2` | Decimal places for final price rounding |
| `rounding_mode` | `roundingMode` | `VARCHAR` | Yes | `HALF_UP` | Mathematical rounding strategy |

---

## Hardcoded Defaults

When `price_config` is empty, `PriceService` creates an in-memory default (not persisted):

```java
DEFAULT_MARKUP_PERCENTAGE = 0.10   // 10%
DEFAULT_CURRENCY           = RUB
```

`deliveryCurrency`, `roundingScale`, and `roundingMode` fall back to:
- `deliveryCurrency` → same as `currency` (no separate delivery denomination)
- `roundingScale` → `2` (two decimal places)
- `roundingMode` → `HALF_UP`

---

## `systemCurrency` in Depth

`systemCurrency` (`currency`) is the **single source of truth** for all monetary values stored and displayed in the application:

- User **balances** are held in this currency.
- All product **final prices** are returned in this currency.
- When you change `systemCurrency`, the service **automatically converts all existing balance accounts** to the new currency using the current exchange rates.

> ⚠️ **Changing the system currency is a destructive, irreversible operation without a proper exchange rate configured.** Always set an exchange rate before switching currencies.

---

## `deliveryCurrency` in Depth

Delivery thresholds (`DeliveryCostConfig.minimumSum`) are compared in `deliveryCurrency`, not `systemCurrency`. This allows delivery rules to stay stable even when the system currency changes.

**When `deliveryCurrency` is `null`:** the engine treats it as equal to `systemCurrency`, so no conversion is performed for delivery threshold checks.

---

## Rounding

### `roundingScale`

Controls **how many decimal places** the final price is rounded to:

| Value | Effect | Example |
|-------|--------|---------|
| `2` | Kopeks / cents | `1450.55` |
| `0` | Whole units | `1451` |
| `-1` | Tens | `1450` |
| `-2` | Hundreds | `1500` |

### `roundingMode`

Standard `java.math.RoundingMode` values:

| Value | Effect |
|-------|--------|
| `CEILING` | Always rounds up — protects margin |
| `HALF_UP` | Standard rounding (≥ 0.5 → up) |
| `FLOOR` | Always rounds down |

Rounding is applied as the **very last step** of price calculation after all additions and markup.

---

## API

| Method | Path | Permission | Description |
|--------|------|-----------|-------------|
| `GET` | `/api/v1/price-config` | `pricing:read` | Read current config |
| `PUT` | `/api/v1/price-config/base` | `pricing:write` | Update markup, currencies, rounding |
| `POST` | `/api/v1/price-config/reset` | `pricing:write` | Reset everything to default |

See [[REST API Reference|REST-API-Reference]] for full request/response schemas.
