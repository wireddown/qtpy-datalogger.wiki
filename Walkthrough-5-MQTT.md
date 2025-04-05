# 📡 Installation

We recommend the [Mosquitto MQTT server] from the Eclipse Foundation.

1. Download the 64-bit binary exe installer for Windows
1. Run the installer and keep the default options

# ⚙️ Configuration

## MQTT server

1. Confirm that the MQTT Broker service starts automatically
   - Open `services.msc` from the Windows run menu
   - Find the entry for `Mosquitto Broker` and confirm the value in the `Startup Type` column shows `Automatic`
1. Update the server configuration to listen for connections on the conventional MQTT port
   - Open the [Mosquitto configuration file] in a text editor
     - `C:\Program Files\mosquitto\mosquitto.conf`
   - Add these lines to the bottom
     ```txt
     listener 1883
     allow_anonymous true
     ```
   - Use `services.msc` to restart the service so that it reloads its settings
   - When you upgrade the server, the installer replaces the configuration file with a new copy
     - Update the configuration file like before and restart the server

## System firewall

Before nodes can connect to the MQTT server, the Windows firewall must allow external connections.

1. Run this command in an Administrator terminal
   ```pwsh
   netsh advfirewall firewall add rule name='Mosquitto MQTT: allow inbound on port 1883 from local subnet' program='C:\Program Files\mosquitto\mosquitto.exe' dir=in action=allow service=any description='This rule allows MQTT clients on the local subnet to connect to this host' profile=private localip=any remoteip=localsubnet localport=1883 remoteport=any protocol=tcp interfacetype=any
   ```

Option-by-option [explanation for `netsh advfirewall`].

```pwsh
# Add a new firewall rule
netsh advfirewall firewall add rule

   # Free-text name
   name='Mosquitto MQTT: allow inbound on port 1883 from local subnet'

   # Which program to guard
   program='C:\Program Files\mosquitto\mosquitto.exe'

   # Which direction connections happen
   dir=in

   # Which action to take when a connection is requested
   action=allow

   # Which service instance to allow
   service=any

   # Free-text description
   description='This rule allows MQTT clients on the local subnet to connect to this host'

   # Which security zone
   profile=private

   # Which local addresses to match
   localip=any

   # Which external addresses to match
   remoteip=localsubnet

   # Which local port to use
   localport=1883

   # Which external port to use
   remoteport=any

   # Which network protocol to use
   protocol=tcp

   # Which network interface to use
   interfacetype=any
```

# ✴️ Command: `qtpy-datalogger server`

Added and **[demonstrated in PR 58]**

## Status

Use the `server` command to get the status of the MQTT broker.
If there are problems, the command prints warning lines with details.

✅ **Example:** running and ready

**`> qtpy-datalogger server`**

```
INFO     Eclipse Mosquitto MQTT v5/v3.1.1 broker
INFO            State  Running
INFO           Status  OK
INFO          Startup  Auto
INFO       Executable  C:\Program Files\mosquitto\mosquitto.exe
INFO           Server  Listening on port 1883
INFO         Firewall  Open on port 1883
```

⛔ **Example:** installed, but unconfigured

**`> qtpy-datalogger server`**

```
WARNING  MQTT broker is not configured to listen for connections!
WARNING    Update the configuration file to listen on port 1883 and restart the service
WARNING  All firewall rules for MQTT connections do not allow connections!
WARNING    Try 'wf.msc' to allow with Administrator privileges
WARNING  All firewall rules for MQTT connections are disabled!
WARNING    Try 'wf.msc' to enable with Administrator privileges
WARNING  This computer's firewall has no rules that support MQTT connections!
WARNING    Run the following in a terminal with Administrator privileges

INFO     netsh advfirewall firewall add rule name='Mosquitto MQTT: allow inbound on port 1883 from local subnet' program='%ProgramFiles%\mosquitto\mosquitto.exe' dir=in action=allow service=any description='This rule allows MQTT clients on the local subnet to connect to this host' profile=private localip=any remoteip=localsubnet localport=1883 remoteport=any protocol=tcp interfacetype=any


INFO     Eclipse Mosquitto MQTT v5/v3.1.1 broker
INFO            State  Running
INFO           Status  OK
INFO          Startup  Auto
INFO       Executable  C:\Program Files\mosquitto\mosquitto.exe
WARNING        Server  Unconfigured
WARNING      Firewall  Unconfigured
```

## Observe

Use the `server --observe` command to capture and print all messages sent to the `qtpy/#` topic tree.

## Publish

Use the `server --publish TOPIC MESSAGE` command to send a string message to a topic.

## Connect

In order to connect to the QT Py device wirelessly, the sensor node runtime needs to be installed.
Connect the QT Py to the computer with USB and run this command.

```pwsh
# Install or upgrade node runtime
qtpy-datalogger equip
```

In addition, the QT Py device needs the WiFi credentials and MQTT server details.
Add these lines to the `settings.toml` file in the root folder of the device.
When using Mosquitto, the broker's IP address is the IP address of the host PC.

```toml
CIRCUITPY_WIFI_SSID="__YOUR_WIFI_NETWORK_NAME__"
CIRCUITPY_WIFI_PASSWORD="__YOUR_WIFI_NETWORK_PASSWORD__"
QTPY_BROKER_IP_ADDRESS="__YOUR_MQTT_BROKER_IP_ADDRESS__"
QTPY_NODE_GROUP="zone1"
```

Use these `qtpy-datalogger` commands to confirm connectivity

```pwsh
# Scan for nodes on the network
qtpy-datalogger connect --discover-only

# Connect using MQTT
qtpy-datalogger connect --node NODE_ID
```

[Mosquitto MQTT server]: https://mosquitto.org/download/
[Mosquitto configuration file]: https://mosquitto.org/man/mosquitto-conf-5.html

[explanation for `netsh advfirewall`]: https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd734783(v=ws.10)
[demonstrated in PR 58]: https://github.com/wireddown/qt-py-s3-daq-app/pull/58