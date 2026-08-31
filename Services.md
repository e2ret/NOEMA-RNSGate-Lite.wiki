# Services — Service management

<img width="800" alt="RNode" src="https://github.com/user-attachments/assets/d9f635bc-c800-42a8-9928-1dab76da3bc1" />

The **SERVICES** tab is the main control panel. It shows the state of all gateway services in real time.

### System metrics

The top bar shows key metrics (refreshed every 10 seconds):

| Metric | Description | Color |
|--------|--------------|-------|
| CPU | CPU load | 🟢 <60% / 🟠 60–85% / 🔴 >85% |
| RAM | Memory usage | 🟢 <70% / 🟠 70–85% / 🔴 >85% |
| DISK | Disk usage | 🟢 <75% / 🟠 75–90% / 🔴 >90% |
| TEMP | CPU temperature | 🟢 <50°C / 🟠 50–70°C / 🔴 >70°C |
| MQTT BROKER | MQTT connection status | OK / ERR |
| LXMF SENT | LXMF messages sent | — |
| LXMF RECEIVED | LXMF messages received | — |

### Services

| Service | Description |
|---------|--------------|
| **noema_lxmf_bridge** | LXMF ↔ MQTT bridge. The main working service |
| **rnsd** | Reticulum daemon. The core of the whole system |
| **i2pd** | I2P daemon. Anonymous network |
| **nomadnet** | Nomadnet node. Page publishing |
| **rbrowser** | Built-in Nomadnet browser |

### Control buttons

- **START** — start a stopped service
- **STOP** — stop a service
- **RESTART** — restart a service
- **RESTART ALL** — restart all services in the correct order

### Network topology

Below the metrics is an animated diagram of the Reticulum network showing active interfaces and their state.
