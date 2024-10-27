# Installation

Follow these in order because these programs rely on those before them.

1. The tool `pyenv` lets you quickly install and easily switch between any version of Python

## pyenv-win

Open Windows Terminal and [install **pyenv-win** with PowerShell] using this command

```pwsh
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
```

Open a new PowerShell tab and confirm that `pyenv` has been installed using this command

```pwsh
pyenv --version
```

```pwsh
pyenv 3.1.1       # or similar
```

## Python

Use `pyenv` to install and select active Python versions.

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
# See all installed and selectable versions
pyenv versions
```

## pipx

## poetry

## poethepoet

# Testing

# Analyzers

## ruff

## pyright

[install **pyenv-win** with PowerShell]: https://pyenv-win.github.io/pyenv-win/docs/installation.html