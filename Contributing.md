# Setup

- Requirements
  - git
  - Python
    - pyenv
    - pipx
    - poetry
    - poe
  - QT Py tools
    - circup

## Do once

```pwsh
# Get the source
git clone https://github.com/wireddown/qt-py-s3-daq-app.git
cd qt-py-s3-daq-app

# Install Python
pyenv update
pyenv install 3.11.9
pyenv global 3.11.9

# Install pipx, poetry, poethepoet
python -m pip install --user pipx
pyenv rehash
pipx install poetry
pipx install poethepoet
poetry self add 'poethepoet[poetry_plugin]'

# Install the dependencies
poetry install
poetry check

# Install the QT Py tools
pipx install circup
```

## PC dev loop

```pwsh
# Run the program
poetry run qtpy_datalogger [OPTIONS]

# Run the tests
poetry poe test

# Run the analyzers
poetry poe lint
```

## QT Py dev loop

## Reference documentation

| Name          | Purpose | Link |
|---------------|---------|------|
| **pyenv-win** | ⚙️ Core tool | https://pyenv-win.github.io/pyenv-win/ |
| **pipx**      | ⚙️ Core tool | https://pipx.pypa.io/stable/ |
| **poetry**    | ⚙️ Core tool | https://python-poetry.org/docs/ |
| **poe**       | ⚙️ Core tool | https://poethepoet.natn.io/index.html |
| **pytest**    | 🧪 Test runner | https://docs.pytest.org/en/stable/ |
| **ruff**      | 🔬 Code analyzer | https://docs.astral.sh/ruff/ |
| **pyright**   | 🔬 Code analyzer | https://microsoft.github.io/pyright |
| **click**     | 📦 Dependency package | https://click.palletsprojects.com/en/8.1.x/ |
| **circup**    | 🤖 QT Py tool | https://github.com/adafruit/circup?tab=readme-ov-file#usage |

# Workflows

## GitHub

- [Using issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues)
- [Collaborating with pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)

# First time setup

If the tools and commands referenced above are not on your system, follow the instructions in these walkthroughs to install and configure them.

1. [Tools](../Walkthrough-1-Tools)
1. [Git](../Walkthrough-2-Git)
1. [Python](../Walkthrough-3-Python)
1. [QT Py](../Walkthrough-4-QT-Py)