# 🧩 Physical structure

```mermaid
graph LR
    AP(🛜 Access Point)
    App(🐍 App)
    MQTT(📨 MQTT)
    QTPy(🐍 QT Py 🅰️)
    QTPy2(🐍 QT Py 🅱️)

    subgraph "🌐 Network"
        AP
    end

    subgraph "💻 PC Host"
        App<-.->MQTT
        MQTT<-.->AP
    end

    subgraph "🧪 Test Zone"
        AP<-.->|🛜 WiFi|QTPy
        AP<-.->|🛜 WiFi|QTPy2
    end
```

**PC host**
- 🐍 Runs the `qtpy-datalogger` application program
- 📨 Runs an MQTT broker service

**QT Py device**
- 🐍 Runs the `qtpy-datalogger` sensor node program
- 🛜 Uses WiFi to connect to the MQTT broker service

# 📡 Communication structure

```mermaid
sequenceDiagram
    🐍 QT Py->>📨 MQTT: connect
    🐍 QT Py->>📨 MQTT: subscribe
    🐍 App->>📨 MQTT: connect
    🐍 App->>📨 MQTT: subscribe
    🐍 App->>+📨 MQTT: identify 📨
    📨 MQTT->>+🐍 QT Py: identify 📨
    🐍 QT Py-->>-📨 MQTT: $DESCRIPTOR 📨
    📨 MQTT-->>-🐍 App: $DESCRIPTOR 📨
    🐍 App->>+📨 MQTT: command 📨
    📨 MQTT->>+🐍 QT Py: command 📨
    🐍 QT Py-->>-📨 MQTT: result 📨
    📨 MQTT-->>-🐍 App: result 📨
    🐍 App->>📨 MQTT: unsubscribe
    🐍 App->>📨 MQTT: disconnect
```

**Actors in the system**
1. **📨 MQTT broker service**
   - Runs when the PC boots
   - Accepts connections from MQTT clients
   - Receives messages from clients on specific topics
   - Forwards messages to any subscribers of those topics
1. **🐍 Datalogger app**
   - Runs when the user starts the program
   - Connects to the MQTT broker as a client
   - Sends messages to discover and control QT Py nodes
1. **🐍 QT Py sensor node**
   - Runs when power is applied
   - Connects to the MQTT broker as a client
   - Responds to messages

**Typical application flow**
1. QT Py sensor node connects and subscribes on boot
1. App connects and subscribes on launch
1. App publishes the identify action to the `broadcast` topic
   - All sensor nodes publish to their `$DESCRIPTOR` topic in response
1. App publishes an action to a specific sensor node's `command` topic
   - The sensor node publishes to its `result` topic in response

# 📄 Source code structure

## Directory map

```
📂 qtpy_datalogger   -- holds both app and node source files
   📂 sensor_node    -- holds only node source files
      📂 snsr        -- sensor_node runtime
         📂 node     -- shared classes and functions
         📂 pysh     -- implements the UART shell
```

## Datalogger app

**`> qtpy-datalogger --help`**
```txt
Usage: qtpy-datalogger [OPTIONS] COMMAND [ARGS]...

  QT Py datalogger control program.

Options:
  --generate-notice PATH          Generate notice.toml file at PATH.
  --list-builtin-modules BOARD_ID PATH
                                  Generate modules.toml file at PATH, where
                                  BOARD_ID is a board name from https://docs.c
                                  ircuitpython.org/en/stable/shared-
                                  bindings/support_matrix.html
  --help                          Show this message and exit.
  -q, --quiet                     Show only error messages.
  -v, --verbose                   Enable verbose messages.
  --version                       Show the version and exit.

Commands:
  connect  Connect to a serial port, preferring a CircuitPython device,...
  equip    Install the QT Py Sensor Node runtime on a CircuitPython device.
  run      Stub entry point for 'run' command.
  server   Query and control the MQTT server.

  Help and home page: https://github.com/wireddown/qt-py-s3-daq-app/wiki
```

**Entry point -- [`console.py`](../tree/main/src/qtpy_datalogger/console.py)**
- Uses `click` library to implement the command line interface commands and options
- Commands then forward to handlers in other source files

**Commands**
- **`connect` -- [`discovery.py`](../tree/main/src/qtpy_datalogger/discovery.py)**
  - Uses `wmi` library to query disk drives
  - Uses `pyserial` library for UART communication
  - Uses [**`network.py`**](../tree/main/src/qtpy_datalogger/network.py) for MQTT communication
- **`equip` -- [`equip.py`](../tree/main/src/qtpy_datalogger/equip.py)**
  - Uses `circup` library to install CircuitPython support libraries
- **`server` -- [`server.py`](../tree/main/src/qtpy_datalogger/server.py)**
  - Uses `wmi` library to query services

## Sensor node

**Entry point -- [`code.py`](../tree/main/src/qtpy_datalogger/sensor_node/code.py)**
- Uses [**`snsr.core`**](../tree/main/src/qtpy_datalogger/sensor_node/snsr/core.py) to handle UART communication
- Uses [**`snsr.rxtx`**](../tree/main/src/qtpy_datalogger/sensor_node/snsr/rxtx.py) to handle MQTT communication