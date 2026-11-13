# Email Network Analysis

This project uses PageRank and Louvain community detection to explore the
SNAP Email-Eu-core network: 1,005 anonymized employees, 42 departments, and
directed, unweighted email links. The analysis is in [`analysis.ipynb`](analysis.ipynb).

## Results

- Without self-loops, PageRank and in-degree are strongly associated
  ($\rho=0.9828$). Self-loops materially change rankings.
- Louvain finds 27 communities (modularity 0.4022), with partial alignment to
  departments (ARI 0.3177, NMI 0.5695).
- The top 10 PageRank nodes have more cross-community and cross-department
  links than the network-wide averages. This is descriptive and does not prove
  brokerage.

### Network and centrality

![Email network with and without self-loops](plots/network_self_loop_comparison.png)

| PageRank vs. in-degree without self-loops | With self-loops |
|:--:|:--:|
| ![Without self-loops](plots/pagerank_vs_indegree_without_loops.png) | ![With self-loops](plots/pagerank_vs_indegree_with_loops.png) |

![Top 15 nodes by PageRank](plots/top_pagerank.png)

### Communities

| Community sizes | Community and department composition |
|:--:|:--:|
| ![Louvain community sizes](plots/community_sizes.png) | ![Community department heatmap](plots/community_department_heatmap.png) |

## Run

Requires Python 3.12 or later (except 3.14.1). From the project root, use
either setup:

```sh
uv sync
uv run jupyter lab analysis.ipynb
```

or

```sh
python -m pip install -r requirements.txt
jupyter lab analysis.ipynb
```

The notebook downloads the SNAP edge list and department labels into `data/`
if they are missing.
