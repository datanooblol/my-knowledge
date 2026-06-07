---
type: source
author: self
domain: customer-analytics
tags: [customer-segmentation, exploratory-data-analysis, cross-dimension-analysis, data-visualization]
status: unprocessed
created: 2026-06-08
series: "Customer Segmentation Analysis"
series-part: 5
---

# Phase 5 — Dimension Interaction Analysis

## Topic
Cross-dimension analysis — how age, price, sequence position, and items
interact with each other within and across segments.

---

## Goal
Phases 2–4 analyze each dimension in isolation.
Phase 5 looks at pairs of dimensions together to reveal interaction effects
that single-dimension analysis would miss.

For example:
- Does price increase with age in all segments, or only some?
- Does spending grow the longer a customer stays, or does it peak early?
- Does the same item command a different price in different segments?

This phase answers:
- Is there an age-linked spend pattern in each segment?
- Do customers spend more or less as they progress through their journey?
- Do segments show different price sensitivity for the same item?

---

## Metrics

| Chart | X-axis | Y-axis | Unit of analysis |
|---|---|---|---|
| Age × Price scatter | Customer age | Price paid | Each interaction as a dot |
| Seq Position × Avg Price | Step in journey (0–19) | Average price at that step | Segment-level average |
| Item × Avg Price | Item name | Average price paid | Top 10 items per segment |

---

## Calculations

### Age × Price
```
Each point = one interaction row (age, price)
Colored by segment

Trend: fit a visual slope per segment
  Upward slope   → older customers in this segment pay more
  Flat cloud     → age and price are independent in this segment
  Downward slope → older customers pay less (rare, worth investigating)
```

### Seq Position × Avg Price
```
For each segment and each seq_position (step 0, 1, 2, ...):
  avg_price[step] = mean(price) for all interactions at that step in that segment

Plot avg_price vs. step number (capped at step 19 for readability)
```

### Item × Avg Price
```
For top 10 most purchased items:
  avg_price[item, segment] = mean(price) for that item in that segment

Grouped bar chart — one bar per segment per item
```

---

## Interpretation Guide

### Age × Price scatter

| Pattern | Meaning |
|---|---|
| Upward slope | Older customers pay more — age-linked premiumization |
| Flat cloud | Price is independent of age — segment is age-homogeneous in spend |
| Downward slope | Older customers pay less — investigate (discounts? loyalty pricing?) |
| Tight cluster | Homogeneous segment — narrow age and price range |
| Spread cloud | Diverse segment — wide range of ages and prices coexist |

### Seq Position × Avg Price

| Pattern | Meaning |
|---|---|
| Rising line | Customers spend more as they progress — upsell is working |
| Falling line | Customers spend less as they progress — downgrade or churn signal |
| Peak then drop | Customers try expensive items early then settle cheaper — trial behavior |
| Flat line | Consistent spend at every stage — habitual buyer, not responding to upsell |
| Rising faster in one segment | That segment has a more effective upsell journey |

### Item × Avg Price

| Pattern | Meaning |
|---|---|
| Same item, same price across segments | Price is fixed — no differentiation |
| Same item, higher price in one segment | That segment buys premium versions or bundles |
| Large gap between segments for one item | Strong price sensitivity difference — consider tiered pricing |

---

## Mock Scenario

### Chart 1 — Age × Price

```
Segment 0: flat cloud, ages 20–28, prices $8–$18
Segment 1: upward slope, ages 28–45, prices $30–$65
Segment 2: flat cloud, ages 24–34, prices $14–$25
```

**Interpretation:**
- Seg 1 shows a clear positive relationship — the older the customer, the more they pay.
  This is age-linked premiumization: as they grow older (and presumably wealthier),
  they upgrade to more expensive products.
- Seg 0 and Seg 2 show flat clouds — age does not predict spend in these groups.
  Price is driven by something else (item choice, promotions, etc.)

---

### Chart 2 — Seq Position × Avg Price

```
Step:      0     1     2     3     4     5     6     7     8     9
Seg 0:   $15   $13   $11   $10    $9     -     -     -     -     -
Seg 1:   $30   $33   $37   $40   $44   $47   $50   $53   $55   $58
Seg 2:   $19   $19   $18   $19   $19   $18    -     -     -     -
```

**Interpretation:**
- Seg 0 drops from $15 at step 0 to $9 by step 4 — customers start with a
  higher purchase then progressively buy cheaper items.
  This is a **trial → downgrade pattern**: they tried the product, weren't
  convinced of the value, and settled for cheaper alternatives.
- Seg 1 rises steadily from $30 to $58 over 9 steps — every stage of the journey
  involves a higher-value purchase. This is a **textbook upsell sequence**.
- Seg 2 is completely flat at ~$19 throughout — these customers spend the same
  amount at every step regardless of how far into their journey they are.
  Classic habitual buyer: not responding to upsell triggers.

---

### Chart 3 — Item × Avg Price

| item | Seg 0 avg price | Seg 1 avg price | Seg 2 avg price |
|---|---|---|---|
| itemA | $31 | $52 | $38 |
| itemB | $12 | $28 | $14 |
| itemC | $16 | $35 | $17 |

**Interpretation:**
- itemA costs $31 in Seg 0 but $52 in Seg 1 for the same item.
  Seg 1 is likely purchasing a premium bundle or a higher-tier version.
  This is a pricing tier opportunity: make the Seg 1 version of itemA
  explicit and market it as a premium product.
- itemB shows a similar gap ($12 vs $28) — Seg 1 consistently pays more
  across all items, confirming they are a fundamentally different spending tier.
- Seg 2 prices are close to Seg 0 — both are budget-oriented segments
  despite their behavioral differences in journey shape.
