# Price Engine — Documentation Hub

This section contains the complete reference for the **Baykul price calculation engine**. It covers everything from global configuration and currency exchange to per-user delivery overrides, the full calculation algorithm, REST API surface, and the underlying database schema.

---

## 📂 Document Map

| Page | What it covers |
|------|----------------|
| [[Global Configuration|Global-Configuration]] | `PriceConfig` entity — markup %, system currency, delivery currency, rounding |
| [[Delivery Rules & Fallback|Delivery-Rules-and-Fallback-Model]] | `DeliveryCostConfig` — global vs. per-user rules, Fallback Model |
| [[Markup & Rounding|Markup-and-Rounding]] | Markup percentage (global/personal fallback) and price rounding |
| [[Price Calculation Algorithm|Price-Calculation-Algorithm]] | Step-by-step calculation algorithm with flowchart |
| [[REST API Reference|REST-API-Reference]] | All REST endpoints for price config & delivery rule management |
| [[Worked Examples|Worked-Examples]] | Six fully worked calculation examples |
| [[Database Schema|Database-Schema]] | DB tables, columns, constraints, indexes, migration history |

---

## ⚡ Quick Start: How is a product price computed?

```
Part.price (source currency)
  → convert to systemCurrency
  → add delivery cost (personal rules → global fallback)
  → apply markup % (user.markupPercentage → global PriceConfig.markupPercentage)
  → round (roundingScale + roundingMode)
  = finalPrice
```

See [[Price Calculation Algorithm|Price-Calculation-Algorithm]] for the complete flowchart and every decision point.
