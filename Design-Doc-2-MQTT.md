# 🤖 Client structure

```mermaid
graph
    App(🐍 host-id-1)
    App2(🐍 host-id-2)
    MQTT(📨 MQTT)
    QTPy(🐍 node-id-1)
    QTPy2(🐍 node-id-2)
    QTPy3(🐍 node-id-3)
    QTPy4(🐍 node-id-4)

    subgraph Server
       MQTT
    end

    subgraph "group-id-b"
        App2
        MQTT<-.->QTPy3
        MQTT<-.->QTPy4
    end

    subgraph "group-id-a"
        App
        MQTT<-.->QTPy
        MQTT<-.->QTPy2
    end

    App<-.->MQTT
    App2<-.->MQTT
```

- Nodes have a unique identifier
- Nodes join a named group
- Typically there is one "host" node which controls other client "sensor nodes"
- MQTT topics use a tree structure to allow separate groups with individual nodes within

# #️⃣ Topic structure

**Topic pattern**

`domain` / `version` / `group` / `node` / `document`

| Segment name | Value              | Purpose |
|--------------|--------------------|---------|
| `domain`     | `qtpy`             | Namespace for this application |
| `version`    | `v1`               | Version of the topic and payload API |
| `group`      | **user defined**   | Namespace for a specific datalogger |
| `node`       | _automatic_        | Unique name for addressable communication |
| `document`   | **One** of         |  |
|              | `acquired-data`    | Receive data from all nodes from the group |
|              | `broadcast`        | Send to all nodes in the group |
|              | `log`              | Receive messages from all nodes in the group |
|              | `$DESCRIPTOR`      | Descriptive identifier for a node |
|              | `command`          | Send a command to a node |
|              | `result`           | Receive a result from a node |

**For `group-id-a` above**

```ini
# Group topics
qtpy/v1/group-id-a/acquired-data
qtpy/v1/group-id-a/broadcast
qtpy/v1/group-id-a/log

# Topics for the host
qtpy/v1/group-id-a/host-id-1/$DESCRIPTOR
qtpy/v1/group-id-a/host-id-1/command
qtpy/v1/group-id-a/host-id-1/result

# Topics for node 1
qtpy/v1/group-id-a/node-id-1/$DESCRIPTOR
qtpy/v1/group-id-a/node-id-1/command
qtpy/v1/group-id-a/node-id-1/result

# Topics for node 2
qtpy/v1/group-id-a/node-id-2/$DESCRIPTOR
qtpy/v1/group-id-a/node-id-2/command
qtpy/v1/group-id-a/node-id-2/result
```

## Group

Group documents and typical use cases

- `acquired-data`
  - a sensor node publishes to this topic to send sensor data to the group
  - a host subscribes to this topic to receive sensor data from nodes in the group
- `broadcast`
  - a sensor node subscribes to this topic to receive messages for its group
  - a host publishes to this topic to send every node in the group the same message
- `log`
  - a sensor node publishes to this topic to send free-form messages to the group
  - a host subscribes to this topic to receive messages from the group

## Node

Node documents and typical use cases

- `$DESCRIPTOR`
  - a system topic with details describing and identifying the node
  - both sensor and host nodes publish to this topic to identify themselves
  - a host subscribes to the wildcard topic `qtpy/v1/group-id-a/+/$DESCRIPTOR` to receive all node identifiers
- `command`
  - a sensor node subscribes to this topic to receive commands
  - a host publishes to this topic to send commands to the node
- `result`
  - a sensor node publishes to this topic to send the outcome from a received command
  - a host subscribes to this topic to receive the outcome from a command it sent

# 📨 Payload structure

Use `qtpy-datalogger server --observe` to inspect live traffic on the network.

## `$DESCRIPTOR`

## Action

**Broadcast example:** identify

**Command example:** custom