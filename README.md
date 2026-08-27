# Customer Segmentation with RFM Analysis and Clustering

## What This Project Does

This project segments an e-commerce customer base into meaningful groups based purely on **purchase behavior** — no demographic data, no surveys, just what customers actually bought, how often, and how recently. It combines a marketing-analytics technique (RFM) with unsupervised machine learning (K-Means and hierarchical clustering) to discover natural customer segments, then validates those segments with two independent methods and visualizes them via PCA.

Unlike the two previous projects in this series, there's no "correct answer" to predict here — no target variable exists. The goal is to find structure the data itself suggests, and then interpret it in business terms.

---

## The Data

The dataset contains roughly 540,000 individual line items from a UK-based online retailer, covering one full year of transactions (December 2010 to December 2011) across 38 countries.

### Cleaning the data

Raw transactional data is messy, and each cleaning decision here was based on a specific, investigated issue rather than a generic rule:

- **~25% of rows had no Customer ID** — since RFM is customer-level by definition, these were removed (this also happened to remove a small number of negative-price "bad debt adjustment" records, which had no customer attached either)
- **Cancelled orders** (invoice numbers starting with "C") were removed — including a single extreme cancellation of nearly 81,000 units, which would have severely distorted that customer's spending total
- **Non-product service codes** (postage, bank charges, manual entries, etc.) were removed — these represent operational costs, not genuine purchases
- **34 remaining rows with zero unit price** were removed — likely free samples or promotional items, which would have artificially inflated purchase frequency without reflecting real spending

After cleaning: **396,340 transaction line items across 4,334 unique customers.**

---

## Step 1: Building RFM Features

Each customer was reduced to three behavioral metrics — a technique with roots in decades of marketing analytics, based on the idea that recent, frequent, high-spending behavior predicts future value better than almost any other signal:

- **Recency**: days since the customer's last purchase (lower is better — a customer who bought yesterday is a very different prospect from one who hasn't bought in 8 months)
- **Frequency**: number of distinct orders placed (captures loyalty and habit, not just a single purchase)
- **Monetary**: total amount spent (the direct economic value, but only meaningful combined with the other two — a single large purchase long ago looks very different from steady, smaller, recent spending)

No single one of these three numbers tells the full story on its own — but together, they build a surprisingly rich behavioral profile from just three values per customer.

### Handling skewed distributions

Both Frequency (skewness = 11.95) and Monetary (skewness = 19.56) were extremely right-skewed — a small number of high-volume, high-spending customers (likely wholesale buyers, given this dataset includes B2B transactions) dwarfed the typical customer's behavior. A log transformation brought both down to a much more workable range (1.21 and 0.40 respectively). Recency, with more moderate skewness (1.24), was left untransformed.

---

## Step 2: Choosing the Number of Segments

Two independent methods were used to decide how many clusters (K) to create, since — unlike supervised learning — there's no ground truth to check against:

- **Elbow method**: plotting how compact the clusters become (inertia) as K increases. The rate of improvement slowed noticeably around K=4.
- **Silhouette score**: measuring how well-separated and internally coherent clusters are, across several candidate values of K. This pointed clearly and consistently toward **K=3**, with scores decreasing steadily for every K tested above it.

K=3 was chosen as the final answer — not just because it scored best on silhouette, but because three segments are also the most immediately actionable for a real business, compared to finer-grained splits that risk being difficult to distinguish meaningfully.

---

## Step 3: The Three Segments

| Segment | Share of Customers | Avg. Recency | Avg. Frequency | Avg. Monetary | Interpretation |
|---|---|---|---|---|---|
| **Champions** | 30.6% | 30 days | 9.7 orders | $5,374 | Active, loyal, high-value — the segment to prioritize for retention |
| **Mid-value** | 46.6% | 55 days | 2.0 orders | $606 | Typical, occasional customers with unclear long-term trajectory |
| **At risk / lost** | 22.7% | 255 days | 1.4 orders | $407 | Haven't purchased in ~8-9 months — the clearest target for a win-back campaign |

The separation between segments is substantial: Champions spend roughly **9 times more** and order **7 times more often** than the At-risk segment, despite making up a similar share of the customer base. This kind of contrast is exactly what RFM segmentation is designed to surface — a business could reasonably act very differently toward each of these three groups.

---

## Step 4: Visualizing the Segments with PCA

With three behavioral features, the data can't be directly visualized on a standard 2D chart. Principal Component Analysis (PCA) compressed the three RFM dimensions down to two components while retaining **93.6%** of the original variance — a strong result, made possible by the fact that Recency, Frequency, and Monetary are inherently related aspects of the same underlying behavior.

Examining what each component represents (its "loadings") revealed a clean interpretation:

- **PC1** (72.1% of variance) combines all three metrics into what amounts to an overall **customer value score** — it rises with higher Frequency and Monetary and falls with higher Recency.
- **PC2** (21.6% of variance) is dominated almost entirely by Recency, capturing "how currently active" a customer is, somewhat independent of their historical value.

Plotting the three clusters along these two components showed visually distinct regions with only modest overlap at the boundaries — consistent with a solid, though not perfect, silhouette score of 0.415.

---

## Step 5: Cross-Validating with a Second Method

To check whether the three-segment structure was a genuine pattern in the data — rather than an artifact of the specific algorithm used — the same data was clustered again using **hierarchical clustering** (Ward's method), a fundamentally different approach that never uses centroids or iterative reassignment.

| | K-Means | Hierarchical |
|---|---|---|
| Champions profile | R=30.1, F=9.7, M=$5,374 | R=27.5, F=10.3, M=$5,733 |
| Mid-value profile | R=54.6, F=2.0, M=$606 | R=42.9, F=2.1, M=$659 |
| At-risk profile | R=255.0, F=1.4, M=$407 | R=228.8, F=1.6, M=$470 |
| Silhouette score | **0.415** | 0.383 |

Both methods converged on the same three-segment structure, with closely matching behavioral profiles for each group. This agreement between two very differently-constructed algorithms is a strong signal that the three segments reflect a real pattern in customer behavior, not a quirk of one particular method. K-Means was carried forward as the final model, given its marginally better silhouette score and lower computational cost.

---

## Summary: What We Learned

The project's value isn't a single clustering output — it's the methodology behind trusting that output: choosing K using two independent metrics rather than a single arbitrary choice, transforming skewed features before applying a distance-based algorithm (a step that's easy to overlook but critical for K-Means specifically), and validating the final segmentation with a second, structurally different clustering method before drawing conclusions.

The resulting three segments — Champions, Mid-value, and At-risk — map directly onto actionable business strategies: retention focus for the highest-value group, and a targeted win-back campaign for the quarter of customers who haven't purchased in the better part of a year.

---

## Tools Used

- **Python** with **Pandas** and **NumPy** for data handling and RFM feature engineering
- **scikit-learn** for K-Means, Agglomerative Clustering, PCA, and clustering evaluation metrics
- **SciPy** for the hierarchical clustering dendrogram
- **Matplotlib** for visualizations