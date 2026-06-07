---
type: source
author: self
domain: customer-analytics
tags: [customer-segmentation, cluster-analysis, radar-chart, data-visualization]
status: unprocessed
created: 2026-06-08
series: "Customer Segmentation Analysis"
series-part: 6
---

# Phase 6 — Visual Cluster Comparison

## Topic
Multi-dimensional radar chart comparison — how segments differ from each other
across all key dimensions simultaneously.

---

## Goal
Previous phases analyze one dimension or interaction at a time.
Phase 6 gives you a single unified view of all segments at once,
making it easy to spot which segments are similar, which are polar opposites,
and which are specialized in one dimension.

This phase answers:
- Which segment is the most dominant overall?
- Are any two segments behaviorally similar enough to consider merging?
- Does any segment have an unusual shape (high in one dimension, low in others)?

---

## Metrics

| Metric | What it represents |
|---|---|
| `seq_length` (normalized) | Engagement and retention level |
| `age` (normalized) | Demographic life-stage |
| `price` (normalized) | Spending tier |
| `unique_items` (normalized) | Breadth of interest / exploration behavior |

All metrics are normalized to a 0–1 scale **relative to other segments**,
not in absolute terms.

---

## Calculation

### Normalization formula
```
normalized = (value - min_across_segments) / (max_across_segments - min_across_segments)

Result:
  0.0 = this segment has the lowest value among all segments for this metric
  1.0 = this segment has the highest value among all segments for this metric
  0.5 = this segment sits exactly in the middle
```

**Important:** A score of 1.0 does not mean "perfect" or "maximum possible".
It means "highest among the clusters you have."

### Example calculation

Avg price per segment: Seg0=$12.50, Seg1=$48.20, Seg2=$18.90

```
min = 12.50  (Seg 0)
max = 48.20  (Seg 1)

Seg 0: (12.50 - 12.50) / (48.20 - 12.50) = 0.00
Seg 1: (48.20 - 12.50) / (48.20 - 12.50) = 1.00
Seg 2: (18.90 - 12.50) / (48.20 - 12.50) = 0.18
```

---

## Interpretation Guide

### Radar shape patterns

| Shape | Meaning |
|---|---|
| Large area (high on all axes) | Power users — dominant across all dimensions |
| Small area (low on all axes) | Entry-level or new customers — low on everything |
| Tall and narrow (high seq, low price) | Long-term but budget buyers — loyal but not high value |
| Wide and short (high price, low seq) | High-spend but short relationship — new premium buyers or one-time big spenders |
| Lopsided (one axis very high, others low) | Specialist segment — extreme in one dimension |
| Two segments overlapping heavily | Behaviorally similar — consider merging or finding finer features |
| Two segments as mirror images | Natural opposites — very different customer types |

### Normalized score reference

| Score | Meaning |
|---|---|
| 1.00 | Highest among all segments |
| 0.75 | Above average |
| 0.50 | Middle of the range |
| 0.25 | Below average |
| 0.00 | Lowest among all segments |

---

## Mock Scenario

### Raw cluster summary

| cluster | avg_seq_length | avg_age | avg_price | avg_unique_items |
|---|---|---|---|---|
| 0 | 2.1 | 24.3 | 12.50 | 1.8 |
| 1 | 9.4 | 35.7 | 48.20 | 6.3 |
| 2 | 4.7 | 29.1 | 18.90 | 2.1 |

### Normalized scores

| cluster | seq_length | age | price | unique_items |
|---|---|---|---|---|
| 0 | 0.00 | 0.00 | 0.00 | 0.00 |
| 1 | 1.00 | 1.00 | 1.00 | 1.00 |
| 2 | 0.36 | 0.42 | 0.18 | 0.07 |

### Interpretation

**Segment 0 — All zeros**
- Lowest on every single dimension
- This is the baseline / entry-level segment
- Young, cheap, short relationship, buys almost nothing else
- Not necessarily "bad" — this may be your acquisition funnel
- Question: are customers graduating from Seg 0 into Seg 2 or Seg 1 over time?

**Segment 1 — All ones**
- Highest on every single dimension
- Older, high-spend, long relationship, diverse basket
- This is your VIP segment — the ideal end-state for customer growth
- Radar shape: large balanced polygon — dominant across all axes

**Segment 2 — Moderate seq and age, very low price and unique_items**
- seq_length score of 0.36 — somewhat engaged but not as retained as Seg 1
- age score of 0.42 — mid-age, between Seg 0 and Seg 1
- price score of only 0.18 — much closer to Seg 0 than Seg 1 in spend
- unique_items score of 0.07 — almost as narrow as Seg 0 despite being older
- Radar shape: slightly taller than Seg 0 on seq and age axes,
  but flat (nearly zero) on price and unique_items
- Interpretation: **mid-tenure customers who have not converted to higher spend**
  They have been around long enough to be like Seg 1 in age,
  but their spending behavior is still close to Seg 0
- This is a stalled growth segment — prime target for upsell campaigns
  The lever to pull: item diversity (unique_items is nearly zero)
  Introduce one new item and measure if price follows

### Segment similarity check
- Seg 0 and Seg 2 are relatively close on price (0.00 vs 0.18) and unique_items (0.00 vs 0.07)
- They are separated mainly by seq_length (0.00 vs 0.36) and age (0.00 vs 0.42)
- Conclusion: do not merge — they represent different lifecycle stages
  (new/casual vs. mid-tenure stalled), even though their spending looks similar
