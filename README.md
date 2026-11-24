# K-Means vs Hierarchical Clustering

This project groups mall customers into segments based on their **annual income** and **spending score**, using two clustering methods:

- **K-Means**, which picks the number of clusters with the **elbow method**
- **Hierarchical (agglomerative) clustering**, which picks the number of clusters with a **dendrogram**

Both methods use the same data and the same number of clusters (5), so you can compare them side by side.

| Notebook | Open in Colab |
|---|---|
| `k_means_clustering.ipynb` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andreibucur1/kmeans-and-hierarchical-clustering/blob/main/k_means_clustering.ipynb) |
| `hierarchical_clustering.ipynb` | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andreibucur1/kmeans-and-hierarchical-clustering/blob/main/hierarchical_clustering.ipynb) |

## Data

The notebooks use 200 customers, each with 2 features:

- **Annual Income (k$)**: ranges from 15 to 137
- **Spending Score (1–100)**: ranges from 1 to 99

There is no feature scaling. Both features are on similar numeric ranges.

## 1. K-Means

### Choosing k: the elbow method

K-Means is trained with k = 1 to 10. For each k, the notebook records the **WCSS** (within-cluster sum of squares), which measures how tightly each cluster is packed around its centre.

![Elbow method](images/elbow.png)

| k | 1 | 2 | 3 | 4 | **5** | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| WCSS | 269,981 | 183,653 | 106,348 | 73,881 | **44,448** | 40,825 | 33,643 | 26,687 | 24,766 | 23,103 |

Up to k = 5, each extra cluster lowers WCSS a lot: about 29,000 from k = 4 to k = 5. From k = 5 to k = 6 it drops by only about 3,600. That bend is the "elbow", so **k = 5**.

### Model

`KMeans(n_clusters=5, init='k-means++', random_state=42)`

![K-Means clusters](images/kmeans_clusters.png)

## 2. Hierarchical clustering

### Choosing the number of clusters: the dendrogram

The dendrogram is built with **Ward linkage** (`scipy.cluster.hierarchy`). At each step, Ward merges the two groups that increase the total within-cluster variance the least.

![Dendrogram](images/dendrogram.png)

A horizontal cut at a distance of about 200 crosses 5 vertical lines, which gives **5 clusters**.

### Model

`AgglomerativeClustering(n_clusters=5, linkage='ward')` (scikit-learn)

![Hierarchical clusters](images/hierarchical_clusters.png)

## Comparison

Both methods find the same 5 customer segments. The cluster numbers and colours differ between the two plots, so the table matches the segments by their averages.

| Segment | K-Means (customers) | Hierarchical (customers) | Average income (k$) | Average spending score |
|---|---|---|---|---|
| Average income, average spending | 81 | 85 | ~55 | ~49 |
| High income, high spending | 39 | 39 | ~86 | ~82 |
| Low income, high spending | 22 | 21 | ~26 | ~79 |
| High income, low spending | 35 | 32 | ~88 | ~17 |
| Low income, low spending | 23 | 23 | ~26 | ~21 |

| Measure | Value |
|---|---|
| Customers placed in the same segment by both methods | **196 of 200** |
| Adjusted Rand Index (agreement between the two methods; 1 = identical) | **0.942** |
| Silhouette score, K-Means (how well separated the clusters are; −1 to 1) | 0.554 |
| Silhouette score, Hierarchical | 0.553 |

**What this shows:**
- On this data, the two methods give almost the same result.
- The only difference is at the edges of the middle group. Hierarchical clustering puts 4 borderline customers (1 low-income/high-spending and 3 high-income/low-spending) into the "average" segment.
- Both splits are equally well separated: their silhouette scores differ by only 0.001.

The comparison numbers above are not in the notebooks. They were computed separately, from the data printed in `k_means_clustering.ipynb`, with scikit-learn 1.9.1. That run gives exactly the same K-Means labels as the ones saved in the notebook.

## How to run

The dataset (`Mall_Customers.csv`) is **not included** in this repository. Put it in the same folder as the notebooks. Both notebooks read the **Annual Income** and **Spending Score** from the 4th and 5th columns (`iloc[:, [3, 4]]` in the hierarchical notebook, `iloc[:, -2:]` in the K-Means one).

### Google Colab

1. Open a notebook with its badge above.
2. In the left sidebar, open **Files** and upload `Mall_Customers.csv`.
3. Run all cells (**Runtime → Run all**).

### Locally

```bash
git clone https://github.com/andreibucur1/kmeans-and-hierarchical-clustering.git
cd kmeans-and-hierarchical-clustering

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install numpy pandas matplotlib scikit-learn scipy jupyter

# copy Mall_Customers.csv into this folder, then:
jupyter notebook
```

## Tech stack

- **Python** (Jupyter / Google Colab)
- **pandas**, **NumPy**: loading and handling the data
- **scikit-learn**: `KMeans`, `AgglomerativeClustering`
- **SciPy**: `linkage`, `dendrogram`
- **Matplotlib**: plots

## Project structure

```
kmeans-and-hierarchical-clustering/
├── k_means_clustering.ipynb       # elbow method + K-Means (k = 5) + cluster plot
├── hierarchical_clustering.ipynb  # dendrogram + agglomerative clustering (5 clusters) + cluster plot
├── images/                        # plots used in this README
└── README.md
```
