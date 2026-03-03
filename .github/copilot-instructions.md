## Build Commands
- Install dependencies: `uv venv /opt/venv --quiet && uv pip install --python /opt/venv/bin/python -e ".[dev]" --quiet && uv pip install --python /opt/venv/bin/python pytest --quiet`
- Run tests: `/opt/venv/bin/python -m pytest --tb=short -q`

## Workflow
- Run tests after making changes
- Commit messages use the using model name e.g. `GPT-5.2`
- Create new branch from `main` and named with using model name e.g. `GPT-5.2`
- push the branch to remote and create a pull request to `main` branch
