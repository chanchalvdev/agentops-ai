# Contributing

Thanks for helping. Bug reports, new eval cases, retrieval and agent
improvements are all welcome.

## Set up

You need Docker, [uv](https://docs.astral.sh/uv/) and [Ollama](https://ollama.com).
Follow the [Quick start](README.md#quick-start) to pull the models and start the database.

## Before you open a pull request

Run the same checks as CI:

```bash
docker compose up -d db
uv run ruff check app tests && uv run ruff format --check app tests
uv run mypy app
uv run pytest -q
cd web && npm run typecheck && npm test
```

- Keep pull requests small and focused on one change.
- Add a test for every bug fix.
- **Changes to prompts, retrieval or agent logic must not lower eval quality.**
  Run the golden set (see [Evaluation](README.md#evaluation)) and include the
  before and after scores in your pull request.

## Security issues

Do not open a public issue. See [SECURITY.md](SECURITY.md).
