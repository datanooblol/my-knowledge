---
type: source
author: GeeksforGeeks
domain: machine-learning
tags: [clustering, cluster-evaluation, silhouette-score, k-means, scikit-learn]
status: unprocessed
created: 2026-06-08
---

# What is Silhouette Score

> Source: https://www.geeksforgeeks.org/machine-learning/what-is-silhouette-score/
> Last updated on source: 19 Jan, 2026

The Silhouette Score is a metric used to evaluate the quality of clustering results. It measures how similar each data point is to its own cluster compared to other clusters, helping assess how well the data has been grouped. This score is widely used to evaluate clustering algorithms like K-Means.

## How the Silhouette Score Works

The Silhouette Score measures how well each data point fits within its assigned cluster and how well-separated it is from other clusters. For each point, two key quantities are calculated:

- **Intra-cluster distance ($a_i$)** — the average distance between the data point and all other points in the same cluster. A smaller value indicates the point is closely aligned with its cluster.
- **Nearest-cluster distance ($b_i$)** — the average distance between the data point and all points in the nearest neighbouring cluster (the next best alternative). A larger value means the point is well-separated from other clusters.

## Silhouette Distance and Score

The silhouette score for a data point combines these two distances to quantify clustering quality:

$$\text{Silhouette Score} = \frac{b_i - a_i}{\max(a_i, b_i)}$$

- if $a_i \ll b_i$ → the point is much closer to its own cluster than others — good clustering
- if $a_i \approx b_i$ → the point lies between clusters — uncertainty
- if $a_i > b_i$ → the point may be misclassified

## What the Silhouette Score Tells Us

The score ranges from -1 to +1:

| Range | Meaning |
|---|---|
| Close to +1 | Point is well-matched to its cluster and far from others — excellent clustering |
| Around 0 | Point is near cluster boundaries or clusters overlap |
| Close to -1 | Point is likely assigned to the wrong cluster — poor clustering |

The source article compares K-Means clustering using 6 centroids vs. 4 centroids — the 4-centroid run has a higher Silhouette Score (0.84), indicating better-defined clusters.

## Calculating Silhouette Score with Python

**Step 1 — Import necessary libraries**
```python
import numpy as np
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
```

**Step 2 — Generate random data** (three groups spread around different centers via a normal distribution)
```python
np.random.seed(7)
x1 = np.random.normal(3, 1, (50, 2))   # Cluster 1 centered at 3
x2 = np.random.normal(7, 1, (50, 2))   # Cluster 2 centered at 7
x3 = np.random.normal(11, 1, (50, 2))  # Cluster 3 centered at 11
```

**Step 3 — Combine all clusters into one dataset**
```python
data = np.vstack((x1, x2, x3))
```

**Step 4 — Apply K-Means clustering**
```python
model = KMeans(n_clusters=3, random_state=7)
predicted_labels = model.fit_predict(data)
```

**Step 5 — Calculate Silhouette Score**
```python
silhouette_val = silhouette_score(data, predicted_labels)
print("Silhouette Score:", silhouette_val)
```

Output:
```
Silhouette Score: 0.6808642416167786
```

A score of 0.68 shows the clustering worked well — points fit well into their own clusters and are clearly separated from others. A score above 0.5 usually means good clustering, and values close to 1.0 indicate strong separation. Since the data was generated with clear, well-separated cluster centers, this result is expected.

## Related ideas

relates-to:: [[01_segment_profile]]
relates-to:: [[05_cluster_comparison]]
relates-to:: [[06_archetype_labels]]

- **[[01_segment_profile]]** (Phase 2 — Segment Profile) judges cluster quality by eye — "a well-formed cluster should show clear differences" and a size-imbalanced segment is a sign "your clustering may not be meaningful." The Silhouette Score gives that same judgment a number.
- **[[05_cluster_comparison]]** (Phase 6 — Visual Cluster Comparison) asks whether two segments are "behaviorally similar enough to consider merging," answered visually via radar-chart overlap. The Silhouette Score's $b_i$ term (nearest-cluster distance) measures that same separation question directly.
- **[[06_archetype_labels]]** (Phase 7 — Archetype Label Generation) flags very-small segments as possible "noise clusters" worth merging away. Low or negative silhouette scores are the standard quantitative signal for spotting exactly that.
