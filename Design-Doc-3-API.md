# Discovery and connection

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
- **`controller.connect_and_subscribe()`**
  - Connect the MQTT broker and subscribe to the topics in the `sensor_node` API
- **`nodes_by_serial_number = controller.scan_for_nodes()`**
  - Scan the group for `sensor_nodes` and return a dictionary of discovered devices indexed by `serial_number`
- **`action = controller.send_action(node_id, command_name, parameters)`**
  - Send a command with the specified parameters to `node_id`
- **`result, sender = controller.get_matching_result(node_id, action)`**
  - Monitor the MQTT messages for a matching result to the specified action
- **`controller.disconnect()`**
  - Disconnect from the MQTT broker

## MQTT

## Dual mode

# Command and result

## ActionInformation

## Reserved commands

### `identify`

### `custom`