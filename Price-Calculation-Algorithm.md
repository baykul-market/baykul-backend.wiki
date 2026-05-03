# Price Calculation Algorithm

> **Source:** `PriceService.calculateProductPrice()` and `PriceService.calculateDeliveryCost()`

---

## Complete Flowchart

```mermaid
flowchart TD
    START(["Request: get price for Part\n(withDelivery flag, User)"])

    START --> S1["① Convert Part.price\nfrom part.currency → systemCurrency\nvia CurrencyExchangeService"]

    S1 --> S2["② Resolve markup %\n(user.markupPercentage ?? PriceConfig.markupPercentage)"]

    S2 --> D1{withDelivery\n= true?}

    D1 -- No --> M1
    D1 -- Yes --> DC1

    DC1["③ Convert basePrice\nsystemCurrency → deliveryCurrency"]
    DC1 --> DC2{user != null\nAND user.id != null?}

    DC2 -- Yes --> DC3["findDeliveryCost(price, userId)\nFallback-aware query:\n① personal rules first\n② global rules as fallback"]
    DC2 -- No --> DC4["findDeliveryCost(price)\nGlobal rules only"]

    DC3 --> DC5{Rule\nfound?}
    DC4 --> DC5

    DC5 -- No --> DC6["deliveryCost = 0"]
    DC5 -- Yes --> DC7{rule.markupType\n= PERCENTAGE?}

    DC7 -- Yes --> DC8["deliveryCostInDeliveryCurrency\n= orderSum × rule.value\n(HALF_UP, scale 2)"]
    DC7 -- No --> DC9["deliveryCostInDeliveryCurrency\n= rule.value (fixed)"]

    DC8 --> DC10["Convert deliveryCost\ndeliveryCurrency → systemCurrency"]
    DC9 --> DC10
    DC6 --> M1

    DC10 --> DC11["finalPrice = basePrice + deliveryCost"]
    DC11 --> M1

    M1["④ Markup\nmarkupAmount = finalPrice × markupPercentage\n(HALF_UP, scale 2)\nfinalPrice = finalPrice + markupAmount"]

    M1 --> R1["⑤ Round\nfinalPrice.setScale(roundingScale, roundingMode)"]

    R1 --> END(["💰 finalPrice in systemCurrency"])

    style START fill:#4f46e5,color:#fff
    style END   fill:#16a34a,color:#fff
    style DC3   fill:#7c3aed,color:#fff
    style DC4   fill:#6b7280,color:#fff
```

---

## Step-by-Step Description

### Step ① — Currency Conversion of Part Price

```java
BigDecimal basePrice = currencyExchangeService.exchange(
    part.getPrice(),
    part.getCurrency(),    // source currency (e.g. EUR)
    getSystemCurrency()    // target: PriceConfig.currency (e.g. RUB)
);
```

- If `part.currency == systemCurrency` → no API call, value is returned as-is.
- Exchange rate is looked up from the `currency_exchange` table.
- Result is scaled to 2dp with `HALF_UP` inside `CurrencyExchangeService.exchange()`.

---

### Step ② — Markup Percentage Resolution

```java
BigDecimal markupPct = (user != null && user.getMarkupPercentage() != null)
    ? user.getMarkupPercentage()            // personal rate
    : iPriceConfigRepository.getMarkupPercentage(); // global rate (default: 0.10)
```

> Markup is resolved early but **applied after delivery** (see Step ④).

---

### Step ③ — Delivery Cost Calculation (conditional)

Only executed when `withDelivery = true`.

#### 3a. Convert order sum to `deliveryCurrency`

```
orderSumInDeliveryCurrency = exchange(basePrice, systemCurrency, deliveryCurrency)
```

If `deliveryCurrency == systemCurrency` (or `deliveryCurrency` is null), this is a no-op.

#### 3b. Find matching delivery rule — Fallback Model

| Condition | Query used | Behavior |
|-----------|-----------|---------|
| `user != null && user.id != null` | Two-arg fallback query | Personal rules checked first; global rules as fallback |
| `user == null` or `user.id == null` | One-arg global-only query | Only global (`user_id IS NULL`) rules considered |

#### 3c. Compute delivery cost in `deliveryCurrency`

| `markupType` | Formula |
|-------------|---------|
| `PERCENTAGE` | `orderSumInDeliveryCurrency × rule.value` (rounded HALF_UP, scale 2) |
| `SUM` | `rule.value` (fixed amount, used as-is) |

#### 3d. Convert back to `systemCurrency`

```
deliveryCost = exchange(deliveryCostInDeliveryCurrency, deliveryCurrency, systemCurrency)
```

#### 3e. Add to price

```
finalPrice = basePrice + deliveryCost
```

---

### Step ④ — Apply Markup

```java
BigDecimal markupAmount = finalPrice.multiply(markupPct)
        .setScale(2, RoundingMode.HALF_UP);
finalPrice = finalPrice.add(markupAmount);
```

> Markup is applied to the **combined** base + delivery cost. Delivery is included in the markup base.

---

### Step ⑤ — Rounding

```java
return finalPrice.setScale(roundingScale, roundingMode);
```

Uses `PriceConfig.roundingScale` and `PriceConfig.roundingMode`. Falls back to `scale=2, mode=HALF_UP` if config is absent.

---

## Key Invariants

| Rule | Why |
|------|-----|
| Currency conversion always happens before threshold comparison | Ensures delivery rules are currency-agnostic |
| Markup is applied after delivery is added | Delivery is part of the markup base |
| Rounding is always the **last** operation | Prevents compounding rounding errors |
| Delivery cost = 0 when no rule matches | System never rejects an order due to missing delivery config |

---

## Service Method Signatures

```java
// Full calculation — primary API for all callers
BigDecimal calculateProductPrice(Part part, boolean withDelivery, User user)

// Convenience overload — resolves authenticated user automatically
BigDecimal calculateProductPrice(Part part, boolean withDelivery)

// Delivery cost only — with Fallback Model (primary)
BigDecimal calculateDeliveryCost(BigDecimal orderSum, User user)

// Delivery cost only — global rules only (deprecated since v1.2.0)
@Deprecated
BigDecimal calculateDeliveryCost(BigDecimal orderSum)
```
