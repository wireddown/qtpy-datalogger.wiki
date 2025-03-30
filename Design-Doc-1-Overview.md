# Physical structure

```mermaid
graph LR
    AP(🛜 Access Point)
    App(🐍 App)
    MQTT(📨 MQTT)
    QTPy(🐍 QT Py S3 🅰️)
    QTPy2(🐍 QT Py S3 🅱️)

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

- 🐍 Runs the `qtpy-datalogger` application
- 📨 Runs an MQTT broker service

**QT Py device**

- 🐍 Runs the `qtpy-datalogger` sensor node
- 🛜 Uses WiFi to connect to the MQTT broker service

# Communication structure

```mermaid
sequenceDiagram
    🐍 QT Py->>📨 MQTT: connect
    🐍 QT Py->>📨 MQTT: subscribe
    🐍 App->>📨 MQTT: connect
    🐍 App->>📨 MQTT: subscribe
    🐍 App->>+📨 MQTT: identify
    📨 MQTT->>+🐍 QT Py: identify
    🐍 QT Py-->>-📨 MQTT: $DESCRIPTOR
    📨 MQTT-->>-🐍 App: $DESCRIPTOR
    🐍 App->>+📨 MQTT: command
    📨 MQTT->>+🐍 QT Py: command
    🐍 QT Py-->>-📨 MQTT: result
    📨 MQTT-->>-🐍 App: result
    🐍 App->>📨 MQTT: unsubscribe
    🐍 App->>📨 MQTT: disconnect
```

# Source code structure
