---
type: source
author: self
domain: customer-analytics
tags: [customer-segmentation, market-basket-analysis, item-affinity, lift-analysis]
status: unprocessed
created: 2026-06-08
series: "Customer Segmentation Analysis"
series-part: 4
---

# Phase 4 — Signature Item Analysis

## Topic
Item-level affinity and transition analysis — what items define each segment and
what do customers naturally buy next.

---

## Goal
Phase 2 shows top items by raw frequency, but frequency alone is misleading.
A popular item bought by everyone is not a defining item for any segment.
Phase 4 uses **lift** to measure over-representation — finding items that are
disproportionately purchased within a segment relative to the global average.

This phase also extracts **item transition pairs** — the most common
(item A → item B) sequences within each segment, revealing natural cross-sell paths.

This phase answers:
- Which items are signature items for each segment?
- Which items does a segment actively avoid?
- What do customers buy after a given item?

---

## Metrics

| Metric | Description |
|---|---|
| `item_lift` | How much more/less a segment buys an item vs. global average |
| `item_transition_pairs` | Most frequent consecutive item pairs within a segment |

---

## Calculations

### Item Lift

```
global_rate(item) = customers who bought item / total customers

segment_rate(item) = customers in segment who bought item / customers in segment

lift = segment_rate(item) / global_rate(item)
```

**Step by step example:**

Total customers: 1,000
Customers who bought itemA globally: 200

```
global_rate(itemA) = 200 / 1000 = 0.20
```

Segment 1 has 300 customers. 150 bought itemA:
```
segment_rate(itemA) = 150 / 300 = 0.50
lift(itemA, Seg1) = 0.50 / 0.20 = 2.5
```

Segment 2 has 400 customers. 60 bought itemA:
```
segment_rate(itemA) = 60 / 400 = 0.15
lift(itemA, Seg2) = 0.15 / 0.20 = 0.75
```

### Item Transitions

```
For each customer sequence, create (current_item, next_item) pairs:

  Customer A: [itemA, itemB, itemC]
  Pairs: (itemA → itemB), (itemB → itemC)

Count all pairs within a segment and rank by frequency.
```

---

## Interpretation Guide

### Lift values

| Lift | Meaning | Action |
|---|---|---|
| > 2.0 | Strongly defines this segment | Use as the segment's identity item |
| 1.5 – 2.0 | Signature item | Good targeting signal |
| 1.0 – 1.5 | Slightly over-represented | Weak signal |
| ≈ 1.0 | No preference | Not useful for differentiation |
| 0.5 – 1.0 | Slightly avoided | Minor negative signal |
| < 0.5 | Actively avoided | Useful for exclusion targeting |

### Lift heatmap
- **Green cells** (lift > 1) → item is a signature for that column's segment
- **Red cells** (lift < 1) → item is avoided by that segment
- **White cells** (lift ≈ 1) → no preference either way
- A row that is green in one segment and red in another = a strong differentiator between those two groups

### Item transitions
- High-frequency transition (A → B) = natural next-purchase path
- If A → B is strong in a premium segment, it is a proven upsell sequence to replicate
- If A → A appears (same item repeated), the customer is in a repeat-purchase loop — habitual buyer

---

## Mock Scenario

### Lift matrix (top items × segments)

| item | Seg 0 | Seg 1 | Seg 2 |
|---|---|---|---|
| itemA | 0.42 | 3.81 | 0.90 |
| itemB | 2.10 | 0.55 | 1.02 |
| itemC | 1.05 | 0.78 | 2.95 |
| itemD | 1.88 | 0.61 | 0.74 |
| itemF | 0.30 | 2.64 | 0.41 |

### Top transitions per segment

| Segment | Transition | Count |
|---|---|---|
| 0 | itemB → itemB | 312 |
| 0 | itemB → itemD | 187 |
| 0 | itemD → itemB | 143 |
| 1 | itemA → itemF | 298 |
| 1 | itemF → itemA | 201 |
| 1 | itemA → itemA | 155 |
| 2 | itemC → itemC | 541 |
| 2 | itemC → itemE | 112 |
| 2 | itemE → itemC | 89 |

### Interpretation

**Segment 0**
- itemB (lift 2.10) and itemD (lift 1.88) are the signature items
- itemA (lift 0.42) and itemF (lift 0.30) are strongly avoided — these are premium items
  that budget buyers don't engage with
- Transitions show a loop between itemB and itemD — customers alternate between
  two cheap items, never moving to higher-value products
- Action: design a promotion that introduces itemC as a stepping stone toward higher value

**Segment 1**
- itemA (lift 3.81) and itemF (lift 2.64) are the two defining premium items
- itemB (lift 0.55) and itemD (lift 0.61) are avoided — they do not buy budget items
- The itemA ↔ itemF transition loop is a premium cross-sell cycle
  These two items reinforce each other — bundle them together
- Action: protect this loop, introduce itemG or other premium items into the cycle

**Segment 2**
- itemC dominates with lift 2.95 — this is a single-item loyalist segment
- itemC → itemC repeat transition (541 counts) confirms they buy nothing else
- itemC → itemE appears 112 times — a small but meaningful pathway out of the loop
- Action: amplify the itemC → itemE path with a recommendation engine
  to gradually expand this segment's basket
