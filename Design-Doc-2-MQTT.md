# 🤖 Client structure

```mermaid
graph
    App(🐍 host_id_1)
    App2(🐍 host_id_2)
    MQTT(📨 MQTT)
    QTPy(🐍 node_id_1)
    QTPy2(🐍 node_id_2)
    QTPy3(🐍 node_id_3)
    QTPy4(🐍 node_id_4)

    subgraph Server
       MQTT
    end

    subgraph "group_id_b"
    App2(🐍 host_id_2)
        MQTT<-.->QTPy3
        MQTT<-.->QTPy4
    end

    subgraph "group_id_a"
        App(🐍 host_id_1)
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

## Node

# 📨 Payload structure

## `$DESCRIPTOR`

## Action

**Broadcast example:** identify

**Command example:** custom