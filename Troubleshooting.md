# 🏠 Development Environment

These commands show information about the tools' versions and configuration. Run these in PowerShell.

```pwsh
# What are the environment variables?
env

# Is a command callable? Where is it?
Get-Command pyenv

# Show installed and selectable versions of Python
pyenv versions

# Show the active version of Python in this folder
pyenv version

# Show the version and location of the active pip
pip --version

# Show the packages installed in this Python environment
pip list --verbose

# List the commands installed by pipx
pipx list

# Show poetry's settings
poetry config --list

# List the poetry plugins
poetry self show plugins

# Show the details for the project's Python environment
poetry env info

# Show the version and location of the project's pip
poetry run pip --version

# Show the packages installed in the project's Python environment
poetry run pip list --verbose

# Show the packages that poetry installed in the project's Python environment
poetry show

# Show the packages used by poetry itself
poetry self show

# Show VS Code extension information
code --list-extensions --show-versions
```

# 💻 Runtime environment

These commands show information about the environment's configuration. Run these in PowerShell.

```pwsh
# Confirm dependencies are satisfied
poetry check

# Enter the virtual environment
poetry shell

# Confirm MQTT server readiness
qtpy-datalogger server

# Confirm QT Py detection
qtpy-datalogger connect --discover-only

# Detect differences between node and source code
qtpy-datalogger equip --compare
```