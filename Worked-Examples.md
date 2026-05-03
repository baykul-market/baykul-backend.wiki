# Worked Examples

All examples use the full calculation pipeline:  
`Part price → convert to systemCurrency → delivery → markup → round`

---

## Example 1 — Simple: Rounding to Hundreds (RUB)

**Setup:**
- Part price: `15 EUR`
- `systemCurrency`: `RUB`, rate `1 EUR = 100 RUB`
- `withDelivery`: `false`
- `markupPercentage`: `10%` (global)
- `roundingScale`: `-2`, `roundingMode`: `CEILING`

**Calculation:**

| Step | Operation | Result |
|------|-----------|--------|
| ① Convert | `15 EUR × 100 = 1500 RUB` | `1500.00 RUB` |
| ② Resolve markup | No personal markup → global `0.10` | `0.10` |
| ③ Delivery | `withDelivery = false` — skipped | — |
| ④ Markup | `1500 × 0.10 = 150.00` → `1500 + 150 = 1650` | `1650.00 RUB` |
| ⑤ Round | `setScale(-2, CEILING)` → rounds to next 100 | **`1700 RUB`** |

---

## Example 2 — Delivery with Independent Currency

**Setup:**
- Part price: `300 BYN`
- `systemCurrency`: `BYN`, `deliveryCurrency`: `EUR`, rate `1 EUR = 3.5 BYN`
- `withDelivery`: `true`
- Delivery rules (global):  
  - `minimumSum=50 EUR` → `SUM 5 EUR`  
  - `minimumSum=100 EUR` → `SUM 0 EUR` (free)
- `markupPercentage`: `0%` (to keep example clean)
- `roundingScale`: `2`, `roundingMode`: `HALF_UP`

**Calculation:**

| Step | Operation | Result |
|------|-----------|--------|
| ① Convert | `300 BYN` (same currency → no-op) | `300.00 BYN` |
| ② Resolve markup | `0.00` | `0.00` |
| ③a Convert to deliveryCurrency | `300 ÷ 3.5 = 85.71 EUR` | `85.71 EUR` |
| ③b Find rule | `85.71 ≥ 50` ✅ · `85.71 < 100` ❌ → **rule `50 EUR → 5 EUR`** wins | `5 EUR` |
| ③c Delivery cost type | `SUM` → `5 EUR` | `5.00 EUR` |
| ③d Convert back | `5 EUR × 3.5 = 17.50 BYN` | `17.50 BYN` |
| ③e Add to price | `300 + 17.50` | `317.50 BYN` |
| ④ Markup | `317.50 × 0.00 = 0` | `317.50 BYN` |
| ⑤ Round | `setScale(2, HALF_UP)` | **`317.50 BYN`** |

---

## Example 3 — Free Delivery Threshold

Same setup as Example 2, but order is `400 BYN`.

| Step | Operation | Result |
|------|-----------|--------|
| ③a Convert | `400 ÷ 3.5 = 114.29 EUR` | `114.29 EUR` |
| ③b Find rule | `114.29 ≥ 100` ✅ → **rule `100 EUR → 0 EUR`** wins | `0 EUR` |
| ③c Delivery cost | `SUM 0.00` | `0.00 EUR` |
| Final | `400 BYN + 0 + 0 markup` | **`400.00 BYN`** |

---

## Example 4 — Personal Delivery Rate Overrides Global

**Setup:**
- Part price: `50 EUR`, `systemCurrency`: `EUR` (no conversion needed)
- `withDelivery`: `true`, `deliveryCurrency`: `EUR`
- User: Alice (custom delivery rate)
- Alice's personal rules: `minimumSum=0 → SUM 2.00 EUR`
- Global rules: `minimumSum=0 → SUM 15.00 EUR`
- `markupPercentage` (Alice): `5%`
- `roundingScale`: `2`, `roundingMode`: `HALF_UP`

**Fallback Model query for Alice (userId provided):**

```sql
WHERE minimumSum <= 50
  AND (user.id = 'alice-uuid' OR user IS NULL)
ORDER BY
  CASE WHEN user.id = 'alice-uuid' THEN 0 ELSE 1 END ASC,
  minimumSum DESC
LIMIT 1
```

→ Both rules qualify (`minimumSum=0 ≤ 50`).  
→ Alice's personal rule has priority `0` — **wins**.

| Step | Operation | Result |
|------|-----------|--------|
| ① Convert | `50 EUR` → no-op | `50.00 EUR` |
| ② Resolve markup | Alice: `0.05` | `0.05` |
| ③b Rule found | Alice's personal: `SUM 2.00 EUR` | `2.00 EUR` |
| ③e Add to price | `50 + 2 = 52.00` | `52.00 EUR` |
| ④ Markup | `52 × 0.05 = 2.60` → `52 + 2.60` | `54.60 EUR` |
| ⑤ Round | `setScale(2, HALF_UP)` | **`54.60 EUR`** |

*If Alice had no personal rules, global rule `15.00 EUR` would apply → final price would be `68.25 EUR`.*

---

## Example 5 — Percentage Delivery Type

**Setup:**
- Part price: `200 EUR`, `systemCurrency`: `EUR`, `deliveryCurrency`: `EUR`
- `withDelivery`: `true`
- Global rule: `minimumSum=100 → PERCENTAGE 0.05` (5% of order)
- `markupPercentage`: `10%`
- `roundingScale`: `0`, `roundingMode`: `CEILING`

| Step | Operation | Result |
|------|-----------|--------|
| ① Convert | `200 EUR` → no-op | `200.00 EUR` |
| ③b Rule found | `200 ≥ 100` → `PERCENTAGE 0.05` | — |
| ③c Delivery cost | `200 × 0.05 = 10.00 EUR` | `10.00 EUR` |
| ③e Add | `200 + 10 = 210.00` | `210.00 EUR` |
| ④ Markup | `210 × 0.10 = 21.00` → `210 + 21 = 231.00` | `231.00 EUR` |
| ⑤ Round | `setScale(0, CEILING)` = round to whole, up | **`231 EUR`** |

---

## Example 6 — No Matching Delivery Rule

**Setup:**
- Part price: `5 EUR`, `systemCurrency`: `EUR`, `deliveryCurrency`: `EUR`
- `withDelivery`: `true`
- Delivery rules: `minimumSum=50 → SUM 5 EUR` (threshold not reached)
- `markupPercentage`: `10%`
- `roundingScale`: `2`, `roundingMode`: `HALF_UP`

| Step | Operation | Result |
|------|-----------|--------|
| ① Convert | `5 EUR` → no-op | `5.00 EUR` |
| ③b Rule found | `5 < 50` — no rule matches | `deliveryCost = 0` |
| ③e Add | `5 + 0 = 5.00` | `5.00 EUR` |
| ④ Markup | `5 × 0.10 = 0.50` → `5 + 0.50` | `5.50 EUR` |
| ⑤ Round | `setScale(2, HALF_UP)` | **`5.50 EUR`** |

> When no delivery rule matches, delivery is always **free** — the system never blocks pricing.
