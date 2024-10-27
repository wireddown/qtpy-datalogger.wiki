# Installation

Order is important because each program uses a previous one.

1. Disable the Python aliases included with Windows because they interfere with these tools
1. We use the tool `pyenv` because it quickly installs and easily switches between any version of Python
1. We use the tool `pipx` because it quickly installs Python tools as commands

## Disable aliases for Python

Open the **Windows Settings** app and navigate to

**⚙️ Settings ➡️ Apps ➡️ Advanced app settings ➡️ App execution aliases**

Scroll down the list and disable these two entries

1. **App Installer**
   * `python.exe`
1. **App Installer**
   * `python3.exe`

## pyenv-win

Open Windows Terminal and [install **pyenv-win** with PowerShell] using this command

```pwsh
# Download the installation script and run it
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
# See all installed and selectable versions
pyenv versions
```

## pipx

Open PowerShell and [install **pipx**] with `python` and `pyenv`

```pwsh
# Install pipx using the active Python version
python -m pip install --user pipx
```

```pwsh
# Make pipx available as a command
pyenv rehash
```

Confirm that `pipx` has been installed

```pwsh
# Show information about installed commands
pipx list
```

## poetry

## poethepoet

# Testing

# Analyzers

## ruff

## pyright

[install **pyenv-win** with PowerShell]: https://pyenv-win.github.io/pyenv-win/docs/installation.html#powershell
[use `pyenv`]: https://pyenv-win.github.io/pyenv-win/#usage
[install **pipx**]: https://pipx.pypa.io/stable/installation/#on-windows