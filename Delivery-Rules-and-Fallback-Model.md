# Delivery Rules (`DeliveryCostConfig`) & Fallback Model

> **Source:** `src/main/java/by/baykulbackend/database/dao/finance/DeliveryCostConfig.java`  
> **Repository:** `IDeliveryCostConfigRepository.java`  
> **Table:** `public.delivery_cost_config`

---

## Overview

Delivery cost rules define **thresholds + costs** that determine how much is added to an order for shipping. The engine picks the single best-matching rule for a given order sum.

As of **v1.2.0**, rules are split into two categories:

| Category | `user_id` column | Who it applies to |
|----------|-----------------|-------------------|
| **Global rules** | `NULL` | All users who have no personal rules |
| **Personal rules** | `<user UUID>` | Specific user only — overrides global rules |

---

## Rule Fields

| Column | Java field | Type | Nullable | Description |
|--------|-----------|------|----------|-------------|
| `id` | `id` | `UUID` | No | Primary key |
| `created_ts` | `createdTs` | `LocalDateTime` | Yes | Auto timestamp |
| `updated_ts` | `updatedTs` | `LocalDateTime` | Yes | Auto timestamp |
| `minimum_sum` | `minimumSum` | `NUMERIC` | No | Minimum order value (in `deliveryCurrency`) to activate this rule |
| `markup_type` | `markupType` | `VARCHAR` | No | `PERCENTAGE` or `SUM` — how the cost is calculated |
| `value` | `value` | `NUMERIC` | No | The cost rate (`0.10` for 10%, or a fixed amount) |
| `user_id` | `user` (`@ManyToOne`) | `UUID FK` | **Yes** | `NULL` = global, non-null = personal override |

---

## Markup Types

### `SUM` — Fixed delivery cost

The `value` field is a **fixed amount in `deliveryCurrency`**.

```
delivery cost = rule.value (in deliveryCurrency)
              → converted back to systemCurrency
```

**Example:** `minimumSum = 0`, `markupType = SUM`, `value = 15.00` (EUR)  
→ "Delivery always costs 15 EUR"

### `PERCENTAGE` — Proportional delivery cost

The `value` field is a **multiplier** (not a percentage in the UI sense).

```
delivery cost = orderSumInDeliveryCurrency × rule.value
              → rounded to 2 decimal places (HALF_UP)
              → converted back to systemCurrency
```

**Example:** `minimumSum = 100`, `markupType = PERCENTAGE`, `value = 0.05`  
→ "For orders over 100 EUR, delivery costs 5% of the order value"

---

## Rule Matching Logic

The engine finds the **best-matching** rule by selecting the rule with the **highest `minimumSum` that is still ≤ the order amount** (in `deliveryCurrency`). This is the classic "step tariff" pattern.

```
Rules:  [0 → 5 EUR], [50 → 3 EUR], [100 → 0 EUR (free)]

Order = 85 EUR in deliveryCurrency
  → rule [0] applies?   yes (85 ≥ 0)
  → rule [50] applies?  yes (85 ≥ 50)  ← highest threshold ≤ 85 → WINNER
  → rule [100] applies? no  (85 < 100)

Delivery cost = 3 EUR
```

---

## The Fallback Model

The Fallback Model is the core innovation introduced in **v1.2.0**. It ensures that:

1. If a user has **personal rules** → use the best-matching personal rule.
2. If a user has **no personal rules** (or is not authenticated) → fall back to the best-matching **global rule**.
3. If no rule matches at all → delivery cost is **`0`**.

### JPQL Query (two-arg overload)

```sql
SELECT dcc FROM DeliveryCostConfig dcc
WHERE dcc.minimumSum <= :price
  AND (dcc.user.id = :userId OR dcc.user IS NULL)
ORDER BY
  CASE WHEN dcc.user.id = :userId THEN 0 ELSE 1 END ASC,
  dcc.minimumSum DESC
LIMIT 1
```

**Explanation:**
- `WHERE` clause admits both personal (`user.id = userId`) and global (`user IS NULL`) rules.
- `ORDER BY` sorts personal rules **before** global ones (priority 0 vs 1).
- Among ties in priority, the rule with the highest `minimumSum` wins.
- `LIMIT 1` takes only the single best match.

### Decision Flowchart

```mermaid
flowchart TD
    A["calculateDeliveryCost(orderSum, user)"] --> B{user != null<br/>AND user.id != null?}
    B -- Yes --> C["findDeliveryCost(price, userId)\nFallback-aware query"]
    B -- No --> D["findDeliveryCost(price)\nGlobal-only query"]

    C --> E{Personal rule<br/>found?}
    E -- Yes --> F["✅ Use personal rule"]
    E -- No --> G{Global rule<br/>found?}
    G -- Yes --> H["✅ Use global rule\n(Fallback)"]
    G -- No --> I["💰 Delivery cost = 0"]

    D --> J{Global rule<br/>found?}
    J -- Yes --> K["✅ Use global rule"]
    J -- No --> I
```

---

## Lifecycle of Personal Rules

### Creating a personal rule

Send `userId` in the `POST /api/v1/price-config/delivery-rule` body. The rule is linked to that user.

### What happens when a user is deleted?

The FK constraint uses `ON DELETE SET NULL`. The rule is **not deleted** — it is automatically promoted to a global rule (`user_id` becomes `NULL`). This is a deliberate safety net.

### Duplicate prevention

- Two **global** rules cannot share the same `minimumSum`.
- Two **personal** rules for the **same user** cannot share the same `minimumSum`.
- A global rule and a personal rule **can** share the same `minimumSum` — they serve different audiences.

---

## Related Docs

- [[Global Configuration|Global-Configuration]] — `deliveryCurrency` setting
- [[Price Calculation Algorithm|Price-Calculation-Algorithm]] — Where delivery cost fits in the full price calculation
- [[REST API Reference|REST-API-Reference]] — CRUD endpoints for delivery rules
- [[Database Schema|Database-Schema]] — Table DDL, FK, indexes
