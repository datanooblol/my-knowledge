---
type: source
author: self
domain: customer-analytics
tags: [customer-segmentation, persona-development, labeling, stakeholder-communication]
status: unprocessed
created: 2026-06-08
series: "Customer Segmentation Analysis"
series-part: 7
---

# Phase 7 — Archetype Label Generation

## Topic
Human-readable segment naming — converting quantitative cluster profiles into
descriptive behavioral archetypes.

---

## Goal
Numbers and charts describe segments precisely but are hard to communicate
to stakeholders or use in campaigns. Archetype labels translate the quantitative
findings into simple names that non-technical teams can act on.

This phase answers:
- What is the simplest name that captures this segment's behavior?
- How do I communicate the difference between segments to my team?
- Which segments need the most urgent intervention?

---

## Metrics

| Component | Source | Options |
|---|---|---|
| Age tag | `avg_age` vs. median | `Mature` or `Young` |
| Price tag | `avg_price` vs. median | `High-val` or `Budget` |
| Seq tag | `avg_seq_length` vs. median | `Loyal` or `Short-term` |

Combined label format:
```
{Age tag} / {Price tag} / {Seq tag}

Examples:
  Mature / High-val / Loyal
  Young / Budget / Short-term
  Young / High-val / Loyal
```

---

## Calculation

### Threshold: median across segments
```
med_age   = median(avg_age   across all segments)
med_price = median(avg_price across all segments)
med_seq   = median(avg_seq_length across all segments)

For each segment:
  age_tag   = "Mature"    if avg_age        > med_age   else "Young"
  price_tag = "High-val"  if avg_price      > med_price else "Budget"
  seq_tag   = "Loyal"     if avg_seq_length > med_seq   else "Short-term"
```

**Why median and not mean?**
Median is more robust to outliers. If one VIP segment has extremely high values,
using the mean would pull the threshold up and mislabel mid-tier segments.

### Example calculation

| cluster | avg_age | avg_price | avg_seq_length |
|---|---|---|---|
| 0 | 24.3 | 12.50 | 2.1 |
| 1 | 35.7 | 48.20 | 9.4 |
| 2 | 29.1 | 18.90 | 4.7 |

```
med_age   = median(24.3, 35.7, 29.1) = 29.1
med_price = median(12.50, 48.20, 18.90) = 18.90
med_seq   = median(2.1, 9.4, 4.7) = 4.7

Segment 0: age=24.3 < 29.1 → Young  | price=12.50 < 18.90 → Budget   | seq=2.1 < 4.7 → Short-term
Segment 1: age=35.7 > 29.1 → Mature | price=48.20 > 18.90 → High-val  | seq=9.4 > 4.7 → Loyal
Segment 2: age=29.1 = 29.1 → Young  | price=18.90 = 18.90 → Budget    | seq=4.7 = 4.7 → Short-term
```

---

## Interpretation Guide

### Auto-label combinations and what they suggest

| Auto-label | Typical profile | Suggested action |
|---|---|---|
| Mature / High-val / Loyal | Long-term VIP buyers | Retention, loyalty rewards, early access |
| Young / High-val / Loyal | Rising premium customers | Nurture — future VIPs in the making |
| Mature / Budget / Loyal | Long-term but low-spend | Upsell — they trust you, nudge them higher |
| Young / Budget / Short-term | New or casual buyers | Re-engagement, onboarding improvement |
| Mature / High-val / Short-term | High-spend but new or irregular | Convert to loyal — they have spending power |
| Young / Budget / Loyal | Engaged but low-spend | Grow basket size and price point over time |

### Warning signs
- **Two segments share the same auto-label** → auto-label is not granular enough.
  Look at Phase 4 item lift to find item-level differences that separate them.
  Manually rename using the dominant item (e.g. "Young / Budget / Loyal → itemC Habitualists").

- **Very small n_customers** → the segment may be a noise cluster rather than
  a real behavioral group. Consider merging it into the nearest segment or
  re-running clustering with a lower k.

- **All segments get the same label** → your clusters are not well-separated on
  these three dimensions. Use Phase 5 or Phase 6 findings to find
  a better differentiating dimension.

---

## Mock Scenario

### Step 1 — Auto-labels generated

| cluster | n_customers | avg_age | avg_price | avg_seq_length | auto_label |
|---|---|---|---|---|---|
| 0 | 4200 | 24.3 | 12.50 | 2.1 | Young / Budget / Short-term |
| 1 | 1800 | 35.7 | 48.20 | 9.4 | Mature / High-val / Loyal |
| 2 | 3100 | 29.1 | 18.90 | 4.7 | Young / Budget / Short-term |

**Problem:** Segment 0 and Segment 2 share the same auto-label.

### Step 2 — Cross-reference Phase 3 (journey)

| cluster | dominant_trajectory | avg_price_delta |
|---|---|---|
| 0 | volatile | -3.20 |
| 2 | flat | -0.40 |

- Seg 0: volatile trajectory, negative price delta → spending is erratic and falling
- Seg 2: flat trajectory, near-zero delta → spending is stable but not growing

These are different behaviors despite the same auto-label.

### Step 3 — Cross-reference Phase 4 (items)

- Seg 0 signature items: itemB (lift 2.10), itemD (lift 1.88) — budget item buyers
- Seg 2 signature item: itemC (lift 2.95) — single-item loyalist

### Step 4 — Refined labels

| cluster | auto_label | refined_label | rationale |
|---|---|---|---|
| 0 | Young / Budget / Short-term | **Entry-level Churners** | Young, falling spend, volatile, short tenure |
| 1 | Mature / High-val / Loyal | **Premium Loyalists** | Long tenure, ascending spend, premium items |
| 2 | Young / Budget / Short-term | **itemC Habitualists** | Stable but stuck on one item, no growth |

### Step 5 — Recommended actions per archetype

| Archetype | Priority | Action |
|---|---|---|
| Entry-level Churners | High — stop the bleed | Re-engagement campaign within 30 days of last purchase |
| Premium Loyalists | High — protect revenue | Loyalty program, early access to new premium items |
| itemC Habitualists | Medium — unlock growth | Recommend itemE as a next purchase alongside itemC |
