# Pricing and Delivery Calculation Logic

This document serves as a reference for the current pricing architecture and outlines how the final product prices are calculated from the supplier's initial cost.

## Core Concepts

The system uses three main components to calculate the final price for a user:
1.  **Currency Exchange**: Converts the original part price into the unified system currency (usually RUB).
2.  **Delivery Cost (Global)**: A delivery fee added based on the base price of the item. It is determined by pre-configured global slabs (minimum sums) and can be either a fixed amount or a percentage.
3.  **Markup Percentage**: The profit margin added on top of the price + delivery. This slab can be personalized per user or fallback to a global default.

## Price Calculation Flow

The calculation always happens at runtime in the `PriceService`, ensuring prices stay updated with current exchange rates and user rules.

```mermaid
graph TD
    A[Supplier Part Price <br>e.g. 10 USD] -->|Currency Exchange| B[[Base Price <br>e.g. 900 RUB]]
    B --> C{Include Delivery?}
    
    C -- Yes --> D[Look up Global Delivery Config <br>based on Base Price]
    D --> E[Add Delivery Cost]
    E --> F{Does User Have <br>Custom Markup?}
    
    C -- No --> F
    
    F -- Yes --> G[Calculate Markup <br>using User's %]
    F -- No --> H[Calculate Markup <br>using Global %]
    
    G --> I[[Final Product Price]]
    H --> I
    
    classDef highlight fill:#f9f,stroke:#333,stroke-width:2px;
    class B,I highlight;
```

### Step-by-step Example

Assume a user has a `10%` personal markup, and the system has a global delivery rule: "Anything under 5000 RUB adds a 5% delivery fee". Let's calculate the price of a **50 EUR** item (assuming 1 EUR = 100 RUB).

1.  **Exchange Currency**: 
    `50 EUR` -> `5000 RUB` (Base Price)
2.  **Apply Delivery** (If requested):
    Since `5000 RUB` matches our delivery rule, we add `5%`.
    Delivery Cost = `5000 * 0.05` = `250 RUB`
    Subtotal = `5250 RUB`
3.  **Apply Markup**:
    User's markup is `10%`. Applied to the subtotal.
    Markup = `5250 * 0.1` = `525 RUB`
4.  **Final Price**:
    `5250 + 525` = **`5775 RUB`**

## Note on Current Limitations
Currently, **Delivery Rates are global**, meaning every user sees the same delivery logic. However, **Markup Rates** are already hybridized (custom per user, fallback to global). 

