# Configs — Configuration file editor

<img width="800" alt="configs" src="https://github.com/user-attachments/assets/0f22bb7e-9833-4469-b068-25c636a8a91b" />

The **CONFIGS** tab lets you edit all the gateway's configuration files right in the browser, no SSH required.

### TEXT mode

Raw config text editor. Tabs:

#### noema_lxmf_bridge

The MQTT bridge config. Main parameters:

```ini
[mqtt]
host = 192.168.1.100    # your MQTT broker's IP
port = 1883
username = mqtt          # login
password = yourpassword  # password
```

After clicking **SAVE**, the service restarts automatically. Connection status is shown in the metrics: **MQTT BROKER: OK**.

#### nomadnet

Nomadnet node configuration: name, description, storage settings.

#### reticulum

Reticulum network configuration: interfaces, LoRa parameters, TCP connections.

Example of adding a TCP interface manually:

```ini
[[Public Node]]
  type = TCPClientInterface
  enabled = yes
  target_host = rmap.world
  target_port = 4242
```

### RETICULUM FORM mode

A visual editor for the Reticulum config. Split into two sections:

#### Core parameters

- `enable_transport` — enable packet transit through the gateway
- `share_instance` — allow local apps to connect
- Shared instance ports

#### Interfaces (INTERFACES)

Interface cards in two columns. Every parameter can be edited for each one.

**Buttons:**

- **+ ADD INTERFACE** — add a new interface, choosing its type (TCP, RNode, Auto, etc.)
- **DELETE** — mark an interface for deletion (applied on save)
- **SAVE & RESTART** — save the config and restart rnsd

### File locations

```
/etc/noema/bridge.cfg          — noema_lxmf_bridge config
~/.reticulum/config            — Reticulum config
~/.nomadnetwork/config         — Nomadnet config
```
