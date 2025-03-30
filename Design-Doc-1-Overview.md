# Physical structure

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

# Communication structure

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
   - The sensor node publishes to its `result` topic response

# Source code structure
