# Database Schema

> All tables live in the `public` schema (PostgreSQL).

---

## Table: `price_config`

Holds the single global price configuration row.

```sql
CREATE TABLE public.price_config (
    id                 UUID         NOT NULL DEFAULT gen_random_uuid(),
    created_ts         TIMESTAMP,
    updated_ts         TIMESTAMP,
    markup_percentage  NUMERIC      NOT NULL,
    currency           VARCHAR(255) NOT NULL,
    delivery_currency  VARCHAR(255),            -- nullable; if NULL → same as currency
    rounding_scale     INTEGER,                 -- nullable; default in code: 2
    rounding_mode      VARCHAR(255),            -- nullable; default in code: HALF_UP

    CONSTRAINT pk_price_config PRIMARY KEY (id)
);
```

**Notes:**
- Only **one row** should ever exist. `PriceService` reads via `findFirst()`.
- `currency` and `delivery_currency` store enum names (e.g. `'RUB'`, `'EUR'`).
- `rounding_mode` stores `java.math.RoundingMode` name (e.g. `'CEILING'`).

---

## Table: `delivery_cost_config`

Holds delivery tariff rules. Supports both global rules (`user_id IS NULL`) and per-user overrides.

```sql
CREATE TABLE public.delivery_cost_config (
    id           UUID         NOT NULL DEFAULT gen_random_uuid(),
    created_ts   TIMESTAMP,
    updated_ts   TIMESTAMP,
    minimum_sum  NUMERIC      NOT NULL,
    markup_type  VARCHAR(255) NOT NULL,   -- 'PERCENTAGE' | 'SUM'
    value        NUMERIC      NOT NULL,
    user_id      UUID,                   -- NULL = global rule; FK → users.id

    CONSTRAINT pk_delivery_cost_config PRIMARY KEY (id),
    CONSTRAINT fk_delivery_cost_config_user
        FOREIGN KEY (user_id) REFERENCES public.users(id)
        ON DELETE SET NULL
);
```

### Indexes

```sql
-- Composite index for fast fallback-aware lookup
CREATE INDEX idx_delivery_cost_config_user_id_minimum_sum
    ON public.delivery_cost_config (user_id, minimum_sum DESC);
```

**Why `minimum_sum DESC`?** The query always wants the **highest threshold ≤ orderSum** — storing in descending order lets PostgreSQL satisfy `LIMIT 1` with a single index seek.

### FK Behaviour

| Event | Effect |
|-------|--------|
| User deleted | `user_id` set to `NULL` — rule becomes global (not deleted) |

---

## Table: `users` (relevant columns only)

```sql
ALTER TABLE public.users
    ALTER COLUMN markup_percentage DROP NOT NULL;  -- nullable since v1.1.0
```

| Column | Type | Nullable | Notes |
|--------|------|----------|-------|
| `id` | `UUID` | No | PK, referenced by `delivery_cost_config.user_id` |
| `markup_percentage` | `NUMERIC` | **Yes** | `NULL` = use global rate from `price_config` |

---

## Migration History

| Version | Changeset ID | File | Description |
|---------|-------------|------|-------------|
| v1.0.0 | 1–3 | `v1.0.0/` | Initial schema (users, parts, orders, etc.) |
| v1.1.0 | 4 | `v1.1.0/sql/01-update-schema-for-pricing.sql` | Allow nullable `markup_percentage` on users; add `delivery_currency`, `rounding_scale`, `rounding_mode` to `price_config` |
| **v1.2.0** | **5** | **`v1.2.0/sql/01-add-user-delivery-rates.sql`** | Add `user_id` column + FK + composite index to `delivery_cost_config` |

### v1.2.0 Migration Detail

```sql
-- Add user_id column (nullable)
ALTER TABLE public.delivery_cost_config
    ADD COLUMN IF NOT EXISTS user_id UUID NULL;

-- Foreign key: ON DELETE SET NULL protects existing rules
ALTER TABLE public.delivery_cost_config
    ADD CONSTRAINT fk_delivery_cost_config_user
        FOREIGN KEY (user_id)
        REFERENCES public.users(id)
        ON DELETE SET NULL;

-- Composite index for fallback-model query performance
CREATE INDEX IF NOT EXISTS idx_delivery_cost_config_user_id_minimum_sum
    ON public.delivery_cost_config (user_id, minimum_sum DESC);
```

**Zero-downtime migration:** All existing rows automatically get `user_id = NULL`, making them global rules — no data migration required. The system continues to work identically for all users until personal rules are explicitly added.

---

## Entity Relationships (ER Diagram)

```mermaid
erDiagram
    price_config {
        UUID id PK
        NUMERIC markup_percentage
        VARCHAR currency
        VARCHAR delivery_currency
        INTEGER rounding_scale
        VARCHAR rounding_mode
        TIMESTAMP created_ts
        TIMESTAMP updated_ts
    }

    delivery_cost_config {
        UUID id PK
        NUMERIC minimum_sum
        VARCHAR markup_type
        NUMERIC value
        UUID user_id FK
        TIMESTAMP created_ts
        TIMESTAMP updated_ts
    }

    users {
        UUID id PK
        VARCHAR login
        NUMERIC markup_percentage
        VARCHAR role
    }

    currency_exchange {
        UUID id PK
        VARCHAR currency_from
        VARCHAR currency_to
        NUMERIC rate
    }

    users ||--o{ delivery_cost_config : "has personal rules"
```

---

## Uniqueness Constraints (enforced in application layer)

> There are no DB-level unique constraints on `(minimum_sum, user_id)` — uniqueness is checked in `PriceService.isNotValidDeliveryCostConfigDto()` before insert/update.

| Scope | Unique on |
|-------|-----------|
| Global rules | `minimum_sum` where `user_id IS NULL` |
| Per-user rules | `(minimum_sum, user_id)` for the same user |

Enforced by:
```java
iDeliveryCostConfigRepository.existsByMinimumSumAndUserIsNullAndIdNotIn(...)
iDeliveryCostConfigRepository.existsByMinimumSumAndUserIdAndIdNotIn(...)
```
