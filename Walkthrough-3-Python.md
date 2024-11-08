# 🐍 Installation

Order is important because each program uses a previous one.

1. Disable the Python aliases included with Windows because they interfere with these tools
1. We use the tool `pyenv` because it quickly installs and easily switches between any version of Python
1. We use the tool `pipx` because it quickly installs Python tools as commands
1. We use the tool `poetry` because it efficiently manages dependencies for Python code
1. We use the tool `poethepoet` because it simplifies common Python development tasks

Further reading on these Python tools, their uses, and how they work together

- [Three python tools to rule them all]
  - However, unlike the author, we let poetry keep control over its Python virtual environment
  - The main workflow difference is that we use `poetry shell` rather than `pyenv rehash` to call commands
- [Python Virtual Environments: A Primer]
  - Explains what Python virtual environments are, why they are useful, and how they work

## Disable aliases for Python

Open the **Windows Settings** app and navigate to

**⚙️ Settings ➡️ Apps ➡️ Advanced app settings ➡️ App execution aliases**

Scroll down the list and disable these two entries

* **App Installer**
  * `python.exe`
* **App Installer**
  * `python3.exe`

## pyenv-win

Open PowerShell in Windows Terminal and [install **pyenv-win**] using this command

```pwsh
# Download the installation script and run it
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
```

Open a new PowerShell tab and confirm that `pyenv` has been installed

```pwsh
# Show the version of pyenv
pyenv --version
```

## Python

Open PowerShell and [use `pyenv`] to install and select active Python versions

```pwsh
# Update the available versions
pyenv update
```

```pwsh
# Find the newest version of a release
pyenv install --list | findstr 3.11
```

```pwsh
# Install a version of Python
pyenv install 3.11.9
```

```pwsh
# Set the active version of Python
pyenv global 3.11.9
```

```pwsh
# Get the active version of Python
pyenv version
```

```pwsh
# Show all installed and selectable versions
pyenv versions
```

## pipx

Open PowerShell and [install **pipx**] with `python` and `pyenv`

```pwsh
# Upgrade the pip installer and then install pipx (uses the active Python version)
python -m pip install --upgrade pip
python -m pip install --user pipx
```

```pwsh
# Make pipx available as a command
python -m pipx ensurepath
```

Confirm that `pipx` has been installed

```pwsh
# Show information about installed commands
pipx list
```

## poetry

Open PowerShell and [install **poetry**] with `pipx`

```pwsh
# Install poetry using pipx
pipx install poetry
```

Confirm that `poetry` has been installed

```pwsh
# Show poetry version information
poetry about
```

## poethepoet

Open PowerShell and [install **poethepoet**] with `pipx`

```pwsh
# Install poethepoet using pipx
pipx install poethepoet
```

Confirm that `poe` has been installed

```pwsh
# Show poe version information
poe --version
```

Add `poethepoet` as a `poetry` plugin

```pwsh
# Add poethepoet as a poetry plugin
poetry self add 'poethepoet[poetry_plugin]'
```

Confirm that `poetry` can use `poe`

```pwsh
# Show all poetry plugins and their versions
poetry self show plugins
```

# 🧪 Testing

This project focuses on writing and running tests that exercise entire features or single functions.
As bugs are fixed, we add tests that confirm the bug remains fixed.

## Acceptance testing

Acceptance tests validate a use-case or workflow for a feature.
They determine whether a user would find the behavior of the code _acceptable_.

## Unit testing

Unit tests validate the outcome from running a function.
They determine whether the code returns the correct output for the specified input.
Input values may be purposefully incorrect or inapplicable to validate that the code correctly handles error cases.

## pytest

We use the [tool `pytest`] to run all of the project's tests.

```pwsh
# Run the tests
pytest

# Print more information about failures
pytest --verbose
```

The Python extension in VS Code automatically [discovers the tests] for this project and lists them in the testing side panel.
In this view, you can also run tests and debug them.

# 🔬 Analyzers

This project focuses on writing readable and unsurprising code.
We run format, structure, and type analysis tools to identify code that doesn't match Python convention.

## ruff

We use the [tool `ruff`] to check and fix [format] and [structure] problems.

**Analyze**

```pwsh
# Find differences from Python convention
ruff check

# Find white space and line length problems
ruff format --diff

# Show an explanation and examples for a violation
ruff rule Z123

# Pipe to the tool 'mdv' to format the explanation
ruff rule Z123 | mdv -
```

**Fix**

```pwsh
# Fix differences from Python convention
ruff check --fix

# Apply formatting rules
ruff format
```

The Python extension in VS Code can identify these problems and often has suggested fixes.

## pyright

We use the [tool `pyright`] to check that functions accept and return [compatible types and variables].

**Analyze**

```pwsh
# Find incompatible or incorrect uses of variables and classes
pyright
```

**Fix**

Fixes are made by hand because `pyright` does not have a fix option.
However, the Python extension in VS Code can identify these problems and often has suggested fixes.

# 🦾 poe

The [tool `poe`] is optional, but it makes running the tests and analyzers easier because we defined [sequence tasks] that call `pytest`, `ruff`, and `pyright` according to their purpose.


```pwsh
# Run 'pytest'
poe test

# Run 'ruff check' then 'ruff format --diff' then 'pyright --dependencies'
poe lint

# Run 'ruff check --fix' then 'ruff format'
poe fix
```

[Three python tools to rule them all]: https://diegoquintanav.github.io/poetry-primer.html
[Python Virtual Environments: A Primer]: https://realpython.com/python-virtual-environments-a-primer/

[install **pyenv-win**]: https://pyenv-win.github.io/pyenv-win/docs/installation.html#powershell
[use `pyenv`]: https://pyenv-win.github.io/pyenv-win/#usage
[install **pipx**]: https://pipx.pypa.io/stable/installation/#on-windows
[install **poetry**]: https://python-poetry.org/docs/#installing-with-pipx
[install **poethepoet**]: https://poethepoet.natn.io/installation.html

[tool `pytest`]: https://docs.pytest.org/en/stable/
[discovers the tests]: https://code.visualstudio.com/docs/python/testing#_test-discovery
[tool `ruff`]: https://docs.astral.sh/ruff/
[structure]: https://docs.astral.sh/ruff/linter/
[format]: https://docs.astral.sh/ruff/formatter/
[tool `pyright`]: https://microsoft.github.io/pyright/#/type-concepts
[compatible types and variables]: https://microsoft.github.io/pyright/#/features

[tool `poe`]: https://poethepoet.natn.io/index.html
[sequence tasks]: https://poethepoet.natn.io/tasks/task_types/sequence.html