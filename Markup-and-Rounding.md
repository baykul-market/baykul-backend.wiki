# Markup & Rounding

> **Sources:**  
> - `src/main/java/by/baykulbackend/database/dao/user/User.java` — `markup_percentage` field  
> - `src/main/java/by/baykulbackend/database/dao/finance/PriceConfig.java` — global markup & rounding  
> - `src/main/java/by/baykulbackend/services/finance/PriceService.java` — `calculateProductPrice()`

---

## Markup Percentage — Two-Level Fallback

Every order includes a **markup** (profit margin) applied to the base price plus delivery. The system uses a two-level fallback model:

```
User.markupPercentage  ─── if NOT NULL ──→  use user's personal rate
        │
        └── if NULL ──────────────────────→  use PriceConfig.markupPercentage
                                             (global default, e.g. 0.10 = 10%)
```

### Code (from `PriceService.calculateProductPrice`)

```java
BigDecimal userMarkupPercentage = (user != null && user.getMarkupPercentage() != null)
        ? user.getMarkupPercentage()
        : getMarkupPercentage();   // reads PriceConfig, falls back to 0.10
```

### The `User.markupPercentage` Field

| Column | Nullable | Default in DB | Meaning when `NULL` |
|--------|----------|---------------|---------------------|
| `markup_percentage` | **Yes** (since v1.1.0) | `NULL` | Use global rate from `PriceConfig` |

Setting a user's markup to `NULL` effectively "resets" them to the global tariff without needing to know what the current global rate is.

> **Important:** `markupPercentage` is stored as a decimal multiplier, not a percentage integer.  
> `0.10` means 10%, `0.05` means 5%, `1.00` means 100% (double the price).

---

## How Markup is Applied

Markup is applied to the **post-delivery** price (delivery cost is included in the markup base):

```
markupBase   = basePrice + deliveryCost
markupAmount = markupBase × markupPercentage   (rounded to 2dp, HALF_UP)
priceBeforeRounding = markupBase + markupAmount
```

This means delivery cost itself is also "marked up". If the intent is to exclude delivery from the markup base, a code-level change to `PriceService` would be required.

---

## Rounding — The Final Step

After markup is applied, the result is rounded using the global `PriceConfig` rounding settings.

### Formula

```java
finalPrice = priceBeforeRounding.setScale(roundingScale, roundingMode);
```

### `roundingScale` Reference

| Value | Rounds to | Input example | Output |
|-------|-----------|---------------|--------|
| `2` | Hundredths (kopeks) | `1450.557` | `1450.56` |
| `1` | Tenths | `1450.557` | `1450.6` |
| `0` | Ones | `1450.557` | `1451` |
| `-1` | Tens | `1450.557` | `1450` |
| `-2` | Hundreds | `1450.557` | `1500` |

### `roundingMode` Reference

| Value | Rule | Use case |
|-------|------|----------|
| `CEILING` | Always towards positive infinity | Protects margin — you never round down |
| `HALF_UP` | Round half away from zero | Standard commercial rounding |
| `FLOOR` | Always towards negative infinity | Customer-friendly rounding |
| `HALF_EVEN` | Banker's rounding | Statistical neutrality |

> **Recommended production setting:** `roundingScale = -2`, `roundingMode = CEILING` for RUB prices (rounds to the next 100 roubles, always up).

---

## Defaults (when no `PriceConfig` row exists)

| Setting | Hardcoded default |
|---------|-------------------|
| `markupPercentage` | `0.10` (10%) |
| `roundingScale` | `2` |
| `roundingMode` | `HALF_UP` |

---

## Admin Operations

| Action | API |
|--------|-----|
| Set global markup % | `PUT /api/v1/price-config/base` → `{ "markupPercentage": 0.15 }` |
| Set rounding | `PUT /api/v1/price-config/base` → `{ "roundingScale": -2, "roundingMode": "CEILING" }` |
| Set user markup % | `PUT /api/v1/users/{id}` → `{ "markupPercentage": 0.05 }` |
| Reset user to global | `PUT /api/v1/users/{id}` → `{ "markupPercentage": null }` |
