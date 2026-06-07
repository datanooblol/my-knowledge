---
type: source
author: self
domain: customer-analytics
tags: [customer-segmentation, customer-journey, sequence-analysis, behavioral-analytics]
status: unprocessed
created: 2026-06-08
series: "Customer Segmentation Analysis"
series-part: 3
---

# Phase 3 — Purchase Journey Analysis

## Topic
Sequence-level behavior analysis — how customers move through their purchase history over time.

---

## Goal
Phase 2 tells you *who* is in each segment. Phase 3 tells you *how they behave over time*.
Since your data is an ordered sequence (not just a bag of purchases), you can extract
directional signals that flat statistics would miss.

This phase answers:
- How long has each customer been active?
- Are customers spending more or less as they progress?
- What did customers buy first, and what are they buying now?
- What is the shape of each customer's price journey?

---

## Metrics

| Metric | Description |
|---|---|
| `age_drift` | Difference between last and first age in sequence — proxy for relationship length |
| `price_delta` | Difference between last and first price — direction of spend change |
| `price_trajectory` | Shape of the full price sequence (ascending / descending / flat / volatile) |
| `first_item` | The item purchased at seq_position 0 — acquisition entry point |
| `last_item` | The item purchased at the final seq_position — current engagement state |

---

## Calculations

### age_drift
```
age_drift = age at last interaction - age at first interaction

Example:
  interactions: [age=24, age=25, age=27]
  age_drift = 27 - 24 = 3 years
```

### price_delta
```
price_delta = price at last interaction - price at first interaction

Example:
  interactions: [price=12, price=18, price=35]
  price_delta = 35 - 12 = +23  (spending more over time)

  interactions: [price=40, price=25, price=15]
  price_delta = 15 - 40 = -25  (spending less over time)
```

### price_trajectory classification
```
Given a list of prices across all interactions:

  ascending  → every step is >= previous  (prices never go down)
  descending → every step is <= previous  (prices never go up)
  flat       → coefficient of variation < 10%  (std / mean < 0.1)
  volatile   → none of the above  (mix of ups and downs)
  single     → only one interaction, no trajectory possible
```

---

## Interpretation Guide

| Metric | Signal | What it means |
|---|---|---|
| High `age_drift` | Long-term customer | Strong relationship, high retention value |
| Low `age_drift` | Short-term customer | New acquisition or early churn |
| Positive `price_delta` | Spending more over time | Upsell success — customer is upgrading |
| Negative `price_delta` | Spending less over time | Downgrade or churn warning |
| `ascending` trajectory | Consistent upgrader | Best customers — nurture them |
| `descending` trajectory | Consistent downgrader | At-risk — needs win-back intervention |
| `flat` trajectory | Habitual consistent buyer | Loyal but not growing — expansion opportunity |
| `volatile` trajectory | Erratic buyer | Deal-seeker or undecided customer |
| `first_item` | Entry point | What acquired them — useful for acquisition campaigns |
| `last_item` | Exit state | What they engage with now — useful for next-best-action |

---

## Mock Scenario

After computing journey features, you get this segment-level summary:

| cluster | avg_age_drift | avg_price_delta | dominant_trajectory |
|---|---|---|---|
| 0 | 0.8 | -3.20 | volatile |
| 1 | 6.2 | +18.50 | ascending |
| 2 | 1.9 | -0.40 | flat |

**Top entry items (first purchase):**
- Segment 0 → itemC (60%), itemB (25%)
- Segment 1 → itemA (72%), itemC (18%)
- Segment 2 → itemC (81%), itemD (12%)

**Top exit items (most recent purchase):**
- Segment 0 → itemB (55%), itemD (30%)
- Segment 1 → itemF (68%), itemA (22%)
- Segment 2 → itemC (88%), itemE (8%)

### Interpretation

**Segment 0**
- Low age drift (0.8 yrs) — these customers haven't been around long
- Negative price delta (-3.20) — they are spending less than when they started
- Dominant trajectory is volatile — no consistent pattern, erratic behavior
- Entry via itemC but exiting via itemB (a cheaper item) — **downgrading signal**
- Action: re-engagement campaign before they fully churn

**Segment 1**
- High age drift (6.2 yrs) — long-term loyal customers
- Strong positive price delta (+18.50) — consistently spending more over time
- Ascending trajectory dominates — these are your **upgraders**
- Enter via itemA (premium item) and exit via itemF (another premium item)
- The itemA → itemF transition is a natural upgrade path — reinforce it
- Action: protect with loyalty rewards, use itemA → itemF as a campaign template

**Segment 2**
- Moderate age drift (1.9 yrs) — mid-tenure customers
- Near-zero price delta (-0.40) — spend is completely flat
- Flat trajectory — habitual buyers who keep purchasing at the same level
- Both enter and exit via itemC — **stuck on a single item**
- They are loyal but not growing — not discovering other products
- Action: introduce itemE or itemD as a next-purchase recommendation since those
  already appear as exit items for a small portion of this segment
