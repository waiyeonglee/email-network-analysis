# Email Network Analysis

## Setup

Install [uv](https://docs.astral.sh/uv/), then sync the project dependencies:

```sh
uv sync
```

Launch the notebook with the managed environment:

```sh
uv run jupyter lab analysis.ipynb
```

Add or update dependencies with `uv add <package>` and commit the resulting
`pyproject.toml` and `uv.lock` changes.