# Contributing

The best way to surface a bug or feature is via GitHub issues. You can also submit a PR. If viable, your submission should include unit tests and pass them. Python code is checked and formatted with [Ruff](https://docs.astral.sh/ruff/).

## Developer Setup

Dependencies and the Python version are managed by [uv](https://docs.astral.sh/uv/). The version comes from `.python-version`.

```sh
uv sync
mise run setup
```

Run the app locally:

```sh
uv run flask run
```

Then open [localhost:5000](http://127.0.0.1:5000/).

Run the linter and the test suite (coverage must stay at 100%):

```sh
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

`mise run check` runs the repository checks the same way CI does.
