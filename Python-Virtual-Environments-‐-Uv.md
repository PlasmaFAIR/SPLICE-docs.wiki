# Python Virtual Environments

- Install uv to manage packages `pip install uv`
- Restart your shell `exec $SHELL`
- Create new venv `uv venv`
- Install local modules using `uv pip install -e ../path/to/project`
- Install online packages using `uv pip install <PACKAGE_NAME>`
- Install from requirements using `uv pip install -r requirements.txt`
- Install from `pyproject.toml` files using `uv pip install .`
- List python modules `uv pip list`
