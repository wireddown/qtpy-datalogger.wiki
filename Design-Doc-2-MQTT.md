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
- Typically there is one "host" node which controls other client "nodes"
- MQTT topics use a tree structure to allow separate groups with individual nodes within

# #️⃣ Topic structure

## Group

**Topic pattern**

Group topics and typical use cases

- `qtpy/v1/test-group/acquired-data`
  - a client publishes to this topic to send sensor data to the group
  - a host subscribes to this topic to receive sensor data from nodes in the group
- `qtpy/v1/test-group/broadcast`
  - a client subscribes to this topic to receive messages for its group
  - a host publishes to this topic to send every node in the group the same message
- `qtpy/v1/test-group/log`
  - a client publishes to this topic to send free-form messages to the group
  - a host subscribes to this topic to receive messages from the group

## Node

Node topics and typical use cases

- `qtpy/v1/test-group/test-node-id/$DESCRIPTOR`
  - a system topic with details describing and identifying the node
  - both client and host nodes publish to this topic to identify themselves
  - a host subscribes to the wildcard topic `qtpy/v1/test-group/+/$DESCRIPTOR` to receive all node identifiers
- `qtpy/v1/test-group/test-node-id/command`
  - a client subscribes to this topic to receive commands
  - a host publishes to this topic to send commands to the node
- `qtpy/v1/test-group/test-node-id/result`
  - a client publishes to this topic to send the outcome from a received command
  - a host subscribes to this topic to receive the outcome from a command it sent


# 📨 Payload structure

## `$DESCRIPTOR`

## Action

**Broadcast example:** identify

**Command example:** custom