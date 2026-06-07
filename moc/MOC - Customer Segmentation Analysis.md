---
type: moc
domain: customer-analytics
tags: [customer-segmentation, behavioral-analytics, clustering]
created: 2026-06-08
---

# MOC — Customer Segmentation Analysis

A 6-phase methodology for turning a raw customer-cluster output into something a
business team can act on: start with *who* is in each segment, move through *how*
they behave over time and *what* they buy, then cross-check dimensions against each
other before compressing everything into a human-readable archetype.

## The phases (in order)

1. [[01_segment_profile|Phase 2 — Segment Profile]] — who's in each segment at a glance (size, age, spend, tenure)
2. [[02_purchase_journey|Phase 3 — Purchase Journey Analysis]] — how each segment's behavior evolves over time (age drift, price trajectory, entry/exit items)
3. [[03_signature_items|Phase 4 — Signature Item Analysis]] — which items define a segment (lift) and what they naturally buy next (transitions)
4. [[04_dimension_interactions|Phase 5 — Dimension Interaction Analysis]] — how dimensions interact (e.g. does spend rise with age, or with journey stage?)
5. [[05_cluster_comparison|Phase 6 — Visual Cluster Comparison]] — a unified radar-chart view across all dimensions, to spot dominant/similar/lopsided segments
6. [[06_archetype_labels|Phase 7 — Archetype Label Generation]] — compress the quantitative profile into a stakeholder-friendly archetype name and action plan

## How the phases build on each other
- Profile (2) sets the baseline — without distinct segments here, later phases won't be meaningful
- Journey (3) and Signature Items (4) add the *behavioral* and *item-level* layers on top of that baseline
- Dimension Interactions (5) and Cluster Comparison (6) cross-check those layers against each other to catch patterns single-dimension views miss
- Archetype Labels (7) is the synthesis step — it explicitly cross-references phases 3 and 4 to break ties when the auto-label isn't granular enough (see the Entry-level Churners vs. itemC Habitualists case)

## Cross-domain links
- [[silhouette-score|What is Silhouette Score]] (`machine-learning`) — formalizes the cluster-quality judgment calls this series makes by eye: Phase 2's "well-formed cluster" check, Phase 6's "similar enough to merge?" question, and Phase 7's "noise cluster" detection all have a direct quantitative counterpart in this metric.

## Open threads / atomic notes to extract later
- The "auto-label collision" technique (Phase 7) — using a secondary phase's data to disambiguate two segments with the same label — feels like a generally reusable idea beyond segmentation
- "Lift" as a way to separate *popular* from *defining* (Phase 4) is a concept worth its own atomic note — it shows up anywhere you compare a subgroup to a global baseline
- The distinction between *trial → downgrade* vs *textbook upsell* journey shapes (Phase 3 / Phase 5) could become a standalone pattern-recognition note
