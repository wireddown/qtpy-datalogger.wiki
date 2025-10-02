# 🏠 Setup

Requirements
- git
- Python
  - pyenv
  - pipx
  - poetry
  - poe
- QT Py tools
  - circup
- Services
  - MQTT broker

## Do once

ℹ️ If these tools and commands are not on your system, go to the section [First time setup](#-first-time-setup) at the bottom.

**Install and configure Python tools**

```pwsh
# Install Python
pyenv update
pyenv install 3.11.9
pyenv global 3.11.9

# Install pipx, poetry, poethepoet
python -m pip install --upgrade pip
python -m pip install --user pipx
python -m pipx ensurepath
pipx install poetry==1.8.4
pipx install poethepoet
poetry self add 'poethepoet[poetry_plugin]'

# Install the QT Py tools
pipx install circup
```

**Get the source**

```pwsh
git clone https://github.com/wireddown/qt-py-s3-daq-app.git
cd qt-py-s3-daq-app
```

**Initialize services**

[Install and configure](Walkthrough-5-MQTT) the MQTT broker

**Initialize QT Py device**

Add these lines to the `settings.toml` file in the root folder of the device

```toml
CIRCUITPY_WIFI_SSID="__YOUR_WIFI_NETWORK_NAME__"
CIRCUITPY_WIFI_PASSWORD="__YOUR_WIFI_NETWORK_PASSWORD__"
QTPY_BROKER_IP_ADDRESS="__YOUR_MQTT_BROKER_IP_ADDRESS__"
QTPY_NODE_GROUP="zone1"
```

## Ready check

**Connect** the QT Py device to the computer with **USB**

```pwsh
# Get latest from upstream
git switch main
git pull

# Install the dependencies
poetry install --sync

# Confirm dependencies are satisfied
poetry check

# Enter the virtual environment
poetry shell

# Confirm MQTT server readiness
qtpy-datalogger server

# Confirm QT Py detection
qtpy-datalogger connect --discover-only

# Confirm node readiness
qtpy-datalogger equip --compare

# Install or upgrade node runtime
qtpy-datalogger equip
```

## Branch updates

When using an **unpublished** development branch

```pwsh
# Get upstream changes
git fetch origin/main

# Replay and resolve your changes on the new main
# - If you published your branch, use: git merge origin/main
git rebase origin/main

# Install dependency updates 
poetry install --sync

# Enter the virtual environment
poetry shell

# Run the program
qtpy-datalogger [OPTIONS]
```

## PC dev loop

- Use `qtpy-datalogger server --observe` to monitor the messages sent between nodes and the host

```pwsh
# ✍️ Save source code changes

# ▶️ Run new code
qtpy-datalogger ...

# Run the tests
poe test

# Run the analyzers
poe lint

# Apply the safe analyzer fixes
poe fix
```

## QT Py dev loop

- **Connect** the QT Py device to the computer with **USB**
- Use `qtpy-datalogger server --observe` to monitor the messages sent between nodes and the host
- Use `qtpy-datalogger connect --port COMxx` to monitor the main run loop on the QT Py node

```pwsh
# ✍️ Save source code changes

# Update the code on the QT Py device
qtpy-datalogger equip --newer-files-only

# When changes require new support libraries
qtpy-datalogger equip [--force]

# ▶️ Run new code
qtpy-datalogger ...

# Run the tests
poe test

# Run the analyzers
poe lint

# Apply the safe analyzer fixes
poe fix
```

# 📚 Reference documentation

## For this project

Design documents for this project are in the wiki under the [**Design Doc X**](Design-Doc-1-Overview) series.

## For support libraries

| Name          | Purpose | Link |
|---------------|---------|------|
| **Python**    | 🐍 Language | https://docs.python.org/3.11/index.html |
| - **Standard library** |  | https://docs.python.org/3.11/library/index.html |
| - **Language reference** |  | https://docs.python.org/3.11/reference/index.html |
| **Host PC**   |  |  |
| - **pyenv-win** | ⚙️ Core tool | https://pyenv-win.github.io/pyenv-win/ |
| - **pipx**      | ⚙️ Core tool | https://pipx.pypa.io/stable/ |
| - **poetry**    | ⚙️ Core tool | https://python-poetry.org/docs/ |
| - **poe**       | ⚙️ Core tool | https://poethepoet.natn.io/index.html |
| - **pytest**    | 🧪 Test runner | https://docs.pytest.org/en/stable/ |
| - **ruff**      | 🔬 Code analyzer | https://docs.astral.sh/ruff/ |
| - **pyright**   | 🔬 Code analyzer | https://microsoft.github.io/pyright |
| - **click**     | ⌨️ Command line interface | https://click.palletsprojects.com/en/8.1.x/ |
| - **pySerial**  | ☎️ Serial port IO | https://pyserial.readthedocs.io/en/stable/pyserial.html |
| - **wmi**       | 💾 Windows system inspection | https://timgolden.me.uk/python/wmi/contents.html |
| - **psutil**    | 🧰 System and process utilities | https://psutil.readthedocs.io/en/latest/ |
| - **gmqtt**     | 📨 MQTT client | https://github.com/wialon/gmqtt |
| - **mosquitto** | 📡 MQTT server | https://mosquitto.org/ | 
| - **ttkbootstrap** | 🖼️ GUI extension | https://ttkbootstrap.readthedocs.io/en/latest/ |
| - **circup**    | 🤖 QT Py tool | https://github.com/adafruit/circup?tab=readme-ov-file#usage |
| **QT Py ESP32-S3** |  |  |
| - **Core modules** | 🛠️ Built-in board IO support | https://docs.circuitpython.org/en/stable/shared-bindings/index.html |
| - **Standard library** | 🛠️ Built-in language support | https://docs.circuitpython.org/en/stable/docs/library/index.html |
| - **External modules** | 🩺 Sensor and peripheral support | https://docs.circuitpython.org/projects/bundle/en/stable/drivers.html |
| - **CircuitPython** | 🔰 Getting started guide | https://learn.adafruit.com/welcome-to-circuitpython/overview |
| - **MiniMQTT** | 📨 MQTT client for CircuitPython | https://docs.circuitpython.org/projects/minimqtt/en/latest/index.html |
| - **ASCII**     | 🔠 Binary codes for serial characters | https://ss64.com/ascii.html |
| - **XTerm**     | ⌨️ Code sequences for terminals | https://invisible-island.net/xterm/ctlseqs/ctlseqs.html |

# 🖖 Pull requests and Issues

See the sections under the [Project Workflows](Project-Workflows) page for outlines.

# 🌱 First time setup

If the tools and commands referenced above are not on your system, follow the instructions in these walkthroughs to install and configure them.

1. [Tools](Walkthrough-1-Tools)
1. [Git](Walkthrough-2-Git)
1. [Python](Walkthrough-3-Python)
1. [QT Py](Walkthrough-4-QT-Py)
1. [MQTT](Walkthrough-5-MQTT)