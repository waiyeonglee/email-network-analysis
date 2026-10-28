# Email Network Analysis: PageRank & Community Detection

Analyze the SNAP Email-Eu-core network with PageRank and Louvain community
detection. The notebook compares centrality rankings, explores communication
communities, and evaluates how those communities relate to department labels.

## Setup

Install [uv](https://docs.astral.sh/uv/) and sync the project dependencies:

```sh
uv sync
```

Launch the notebook from the repository root:

```sh
uv run jupyter lab analysis.ipynb
```

The first run downloads the public dataset into `data/`. Add or update
dependencies with `uv add <package>` and commit the resulting `pyproject.toml`
and `uv.lock` changes.
