---
type: source
author: self
domain: customer-analytics
tags: [customer-segmentation, cohort-profiling, behavioral-analytics, clustering]
status: unprocessed
created: 2026-06-08
series: "Customer Segmentation Analysis"
series-part: 2
---

# Phase 2 — Segment Profile

## Topic
Univariate profiling of each cluster — who is in each group at a glance.

---

## Goal
Before analyzing behavior, you need to understand the basic composition of each segment.
This phase answers:
- How many customers are in each segment?
- How old are they?
- How much do they spend?
- How long have they been active?
- How many different items do they buy?

A well-formed cluster should show clear differences across these dimensions.
If all segments look identical here, it is a signal to revisit your embedding or clustering approach.

---

## Metrics

| Metric | Description |
|---|---|
| `n_customers` | Number of unique customers in the segment |
| `avg_seq_length` | Average number of interactions (purchases) per customer |
| `avg_age` | Average customer age across all interactions in the segment |
| `avg_price` | Average price paid per interaction |
| `avg_unique_items` | Average number of distinct items purchased per customer |

---

## Calculations

### avg_seq_length
```
seq_length per customer = max(seq_position) + 1

avg_seq_length = mean(seq_length) across all customers in segment
```

### avg_age
```
mean_age per customer = mean(age) across all their interactions

avg_age = mean(mean_age) across all customers in segment
```

### avg_price
```
mean_price per customer = mean(price) across all their interactions

avg_price = mean(mean_price) across all customers in segment
```

### avg_unique_items
```
unique_items per customer = count of distinct items purchased

avg_unique_items = mean(unique_items) across all customers in segment
```

---

## Interpretation Guide

| Metric | High value means | Low value means |
|---|---|---|
| `n_customers` | Large segment — dominant group | Small segment — niche or noise |
| `avg_seq_length` | Long-term, retained customers | New or churned customers |
| `avg_age` | Mature / older demographic | Young demographic |
| `avg_price` | High spenders — revenue drivers | Budget buyers |
| `avg_unique_items` | Exploratory buyers — broad interest | Habitual buyers — narrow interest |

**Size imbalance warning:**
If one segment contains 80%+ of all customers, your clustering may not be meaningful.
Consider increasing k or re-evaluating your embedding quality.

---

## Mock Scenario

You have 9,100 customers split into 3 segments after clustering.

| cluster | n_customers | avg_seq_length | avg_age | avg_price | avg_unique_items |
|---|---|---|---|---|---|
| 0 | 4200 | 2.1 | 24.3 | 12.50 | 1.8 |
| 1 | 1800 | 9.4 | 35.7 | 48.20 | 6.3 |
| 2 | 3100 | 4.7 | 29.1 | 18.90 | 2.1 |

### Interpretation

**Segment 0 — Largest group (4,200 customers)**
- Youngest customers (avg age 24)
- Lowest spend ($12.50) and fewest interactions (2.1 steps)
- Only 1.8 unique items on average
- These are likely **new or casual buyers** who tried the product briefly and did not return

**Segment 1 — Smallest but highest value (1,800 customers)**
- Oldest customers (avg age 35)
- Highest spend ($48.20) and longest sequences (9.4 steps)
- Most diverse purchases (6.3 unique items)
- These are your **power users / VIPs** — protect them with retention campaigns

**Segment 2 — Middle tier (3,100 customers)**
- Mid-range on all dimensions
- Slightly higher seq_length than Seg 0 but much lower price and unique items than Seg 1
- These are **occasional mid-tier buyers** who are active but not deeply engaged
- Good candidates for upsell or item-diversity campaigns

### What to do next
- Segment 1 → retention and loyalty rewards
- Segment 2 → introduce new items, nudge toward Segment 1 behavior
- Segment 0 → re-engagement campaigns, understand why they dropped off early
