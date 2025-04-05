# 🔭 Discovery and communication

## MQTT

[**`network.py`**](../tree/main/src/qtpy_datalogger/network.py)

Use `query_nodes_from_mqtt()` to get information about any nodes that are online and connected to the MQTT broker.

**`QTPyController`**

Use this class to scan for QT Py devices on the network and communicate with them.

```python
# Initialize
controller = QTPyController(...)
await controller.connect_and_subscribe()
online_nodes = await controller.scan_for_nodes()
...

# Main program loop
sent_action = await controller.send_action(node_id, command_name, command_parameters)
response_parameters, sender_information = await controller.get_matching_result(node_id, sent_action)
...

# Exit
await controller.disconnect()
```

## UART

[**`discovery.py`**](../tree/main/src/qtpy_datalogger/discovery.py)

Use `discover_qtpy_devices()` to get information about any nodes that are connected with USB.

Use the `pyserial` package to communicate with the device's serial port.

```python
# Initialize
qtpy_devices = discover_qtpy_devices()
uart = serial.serial_for_url(device.com_port, ...)
uart.open()

# Main program loop
uart.write(command_bytes)
result_bytes = uart.read()
...

# Exit
uart.close()
```

## QTPyDevice

This dataclass holds information about a QT Py device. _[See usage in source](https://github.com/search?q=repo%3Awireddown%2Fqt-py-s3-daq-app+QTPyDevice&type=code)_

- These details are **always available**, even for QT Py devices without `qtpy_datalogger` installed
  - `device_description` -- Manufacturer product description for the QT Py device
  - `python_implementation` -- The origin and version of the Python interpreter on the QT Py device
  - `serial_number`  -- The serial number for the QT Py device
- When the device has **`qtpy_datalogger` installed**, these details are available
  - `snsr_version` -- The version of `qtpy_datalogger` installed on the QT Py device
- When the device is **connected with USB**, these details are available
  - `com_id` -- System hardware identifiers for the QT Py device's UART port
  - `com_port` -- System name for the QT Py device's UART port
  - `drive_label` -- Name for the QT Py device's storage volume
  - `drive_root` -- System name for the QT Py device's storage volume
- When the device is **connected to the MQTT broker**, these details are available
  - `ip_address` -- The IPv4 address for the QT Py device
  - `node_id` -- The MQTT client identifier for the QT Py device

## QTPyController

This class detects and controls QT Py sensor nodes. _[See usage in source](https://github.com/search?q=repo%3Awireddown%2Fqt-py-s3-daq-app+QTPyController&type=code)_

- **`controller = QTPyController(broker_host, group_id, mac_address, ip_address)`**
  - Initialize a new `QTPyController` instance with the specified settings
- **`await controller.connect_and_subscribe()`**
  - Connect the MQTT broker and subscribe to the topics in the `sensor_node` API
- **`nodes_by_serial_number = await controller.scan_for_nodes()`**
  - Scan the group for `sensor_nodes` and return a dictionary of discovered devices indexed by `serial_number`
- **`action = await controller.send_action(node_id, command_name, parameters)`**
  - Send a command with the specified parameters to `node_id`
- **`result, sender = await controller.get_matching_result(node_id, action)`**
  - Monitor the MQTT messages for a matching result to the specified action
- **`await controller.disconnect()`**
  - Disconnect from the MQTT broker

# ✴️ Commands and results

Messages sent to both `command` and `result` topics use the same payload, `ActionPayload`, which contains an `ActionInformation` object and a `SenderInformation` object.

## ActionInformation

This class has three properties. _[See usage in source](https://github.com/search?q=repo%3Awireddown%2Fqt-py-s3-daq-app+ActionInformation&type=code)_
- `command`
  - A string used to specify the action in the message
  - This string must be the same for both `command` and `result` topics
- `parameters`
  - A dictionary used to specify input or output settings
  - This dictionary can differ between `command` and `result` topics to support the program's needs
- `message_id`
  - A string used to identify the action message
  - This allows the program to match a `result` message to its `command` message

## Reserved actions

These action names are defined by the core runtime and programs cannot change their implementation.

### `identify`

- This action is the **only** command that **does not use** the `command`-`result` pattern
- Instead, when a node receives this command, it publishes a `DescriptorPayload` to its `$DESCRIPTOR` topic

```json
{
    "command": "identify",
    "parameters": {},
    "message_id": "identify-1"
}
```

### `custom`

- This action recreates the behavior of a system call that uses standard-in and standard-out
- The `parameters` dictionary has one format for the `command` topic and a different format the `result` topic
  - For `command` topics, the `parameters` dictionary has a single string entry named `input` -- to mimic stdin
  - For `result` topics, the `parameters` dictionary has two entries
    - A string entry named `output` -- to mimic stdout
    - A boolean entry named `complete` -- to support "multi-line" results in MQTT

**When published to `command`**
```json
{
    "command": "custom",
    "parameters": {
        "input": "input from keyboard"
    },
    "message_id": "custom-1"
}
```

**When published to `result`**
```json
{
    "command": "custom"
    "parameters": {
        "output": "received: input from keyboard",
        "complete": true
    },
    "message_id": "custom-1",
}
```