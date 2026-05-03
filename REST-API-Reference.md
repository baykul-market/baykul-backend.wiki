# REST API Reference

> **Controller:** `PriceConfigController`  
> **Base path:** `/api/v1/price-config`  
> **Authentication:** Bearer JWT required on all endpoints

---

## Permissions

| Permission | Grants |
|-----------|--------|
| `pricing:read` | Read global config and delivery rules |
| `pricing:write` | Create, update, delete delivery rules; update base config; reset |

---

## Endpoints

### `GET /api/v1/price-config`

Returns the global price configuration and all **global** delivery rules (`user_id IS NULL`).

**Permission:** `pricing:read`

**Response `200`:**
```json
{
  "markupPercentage": 0.10,
  "systemCurrency": "RUB",
  "deliveryCurrency": "EUR",
  "roundingScale": -2,
  "roundingMode": "CEILING",
  "deliveryCostConfigs": [
    {
      "id": "aabbccdd-0000-0000-0000-000000000001",
      "minimumSum": 0,
      "markupType": "PERCENTAGE",
      "value": 0.10,
      "userId": null
    },
    {
      "id": "aabbccdd-0000-0000-0000-000000000002",
      "minimumSum": 100,
      "markupType": "SUM",
      "value": 5.00,
      "userId": null
    }
  ]
}
```

> **Note:** `deliveryCostConfigs` contains only global rules. Use `GET /delivery-rule/user/{userId}` for personal rules.

---

### `PUT /api/v1/price-config/base`

Updates global base configuration. All body fields are **optional** — only supplied fields are updated.

**Permission:** `pricing:write`

**Request body:**
```json
{
  "markupPercentage": 0.15,
  "systemCurrency": "BYN",
  "deliveryCurrency": "EUR",
  "roundingScale": -2,
  "roundingMode": "CEILING"
}
```

| Field | Type | Constraint |
|-------|------|-----------|
| `markupPercentage` | `decimal` | ≥ 0 |
| `systemCurrency` | `string` (Currency enum) | Must be a supported currency code |
| `deliveryCurrency` | `string` (Currency enum) | Can be `null` to unset |
| `roundingScale` | `integer` | Any integer (negative = round to tens/hundreds) |
| `roundingMode` | `string` (RoundingMode enum) | `CEILING`, `HALF_UP`, `FLOOR`, `HALF_EVEN`, etc. |

> ⚠️ Changing `systemCurrency` triggers an automatic recalculation of all user balances.

**Response `200`:**
```json
{ "update_base_config": "true" }
```

**Response `400`:**
```json
{ "error_markup": "Markup percentage must be greater than or equal to zero" }
```

---

### `POST /api/v1/price-config/delivery-rule`

Creates a new delivery rule. Setting `userId` creates a **personal override** for that user; omitting it creates a **global rule**.

**Permission:** `pricing:write`

**Request body — Global rule:**
```json
{
  "minimumSum": 0,
  "markupType": "PERCENTAGE",
  "value": 0.10
}
```

**Request body — Personal rule:**
```json
{
  "minimumSum": 0,
  "markupType": "SUM",
  "value": 3.50,
  "userId": "123e4567-e89b-12d3-a456-426614174000"
}
```

| Field | Required | Constraint |
|-------|----------|-----------|
| `minimumSum` | ✅ | ≥ 0; must be unique within the same scope (global or user) |
| `markupType` | ✅ | `PERCENTAGE` or `SUM` |
| `value` | ✅ | ≥ 0 |
| `userId` | ❌ | Must exist in `users` table if provided |

**Response `200`:**
```json
{
  "save_delivery_rule": "true",
  "id": "new-rule-uuid"
}
```

**Response `400`** (examples):
```json
{ "error": "Minimum sum must be greater than or equal to zero" }
{ "error": "Global delivery cost rule with this minimum sum already exists" }
{ "error": "Delivery cost rule with this minimum sum already exists for this user" }
```

**Response `404`:**
```json
{ "error": "User not found: 123e4567-e89b-12d3-a456-426614174000" }
```

---

### `PUT /api/v1/price-config/delivery-rule`

Updates an existing delivery rule by `id`. The `user` association is **immutable** — the ownership of a rule cannot be changed via this endpoint. Delete and re-create if ownership change is needed.

**Permission:** `pricing:write`

**Request body:**
```json
{
  "id": "aabbccdd-0000-0000-0000-000000000001",
  "minimumSum": 50,
  "markupType": "SUM",
  "value": 7.00
}
```

**Response `200`:**
```json
{
  "save_delivery_rule": "true",
  "id": "aabbccdd-0000-0000-0000-000000000001"
}
```

**Response `404`:**
```json
{ "error": "Delivery cost rule not found" }
```

---

### `DELETE /api/v1/price-config/delivery-rule?id={uuid}`

Deletes a delivery rule by ID. Works for both global and user-specific rules.

**Permission:** `pricing:write`

**Query param:** `id` — UUID of the rule to delete.

**Response `200`:**
```json
{ "delete_delivery_rule": "true" }
```

**Response `404`:**
```json
{ "error": "Delivery cost rule not found" }
```

---

### `GET /api/v1/price-config/delivery-rule/user/{userId}`

Returns all **personal** delivery rules assigned to a specific user, ordered by `minimumSum` ascending.

**Permission:** `pricing:read`

**Path param:** `userId` — UUID of the user.

**Response `200`:**
```json
[
  {
    "id": "aabbccdd-0000-0000-0000-000000000010",
    "minimumSum": 0,
    "markupType": "SUM",
    "value": 3.50,
    "userId": "123e4567-e89b-12d3-a456-426614174000"
  }
]
```

**Response `404`:**
```json
{ "error": "User not found: 123e4567-e89b-12d3-a456-426614174000" }
```

---

### `POST /api/v1/price-config/reset`

Resets **all** price configuration: deletes the `PriceConfig` row AND all delivery rules (global + user-specific). Also converts all user balances back to the default currency (`RUB`).

**Permission:** `pricing:write`

> ⚠️ **Destructive and irreversible.** All custom delivery rules for all users will be lost.

**Response `200`:**
```json
{ "reset_all_configs": "true" }
```

---

## Error Codes Summary

| HTTP Status | Condition |
|-------------|-----------|
| `400` | Validation failure (invalid value, duplicate minimum sum) |
| `401` | Missing or invalid JWT |
| `403` | Insufficient permission (`pricing:read` / `pricing:write`) |
| `404` | Rule not found, User not found |
| `409` | *(Currency exchange only)* — duplicate exchange rate |
