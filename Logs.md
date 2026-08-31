# Logs — Service logs

<img width="800" alt="Logs"  src="https://github.com/user-attachments/assets/3b119947-af2e-4018-ac75-4d692ecb2061" />

The **LOGS** tab shows system service logs without needing SSH.

### Controls

| Element | Description |
|---------|-------------|
| Service selector | noema_lxmf_bridge, rnsd, nomadnet, dashboard, rbrowser |
| **↻ Refresh** | Manually refresh the log |
| **Auto** | Auto-refresh every 3 seconds |
| **Clear view** | Clear the display (the log on disk is not deleted) |

### What to look at

#### noema_lxmf_bridge

MQTT bridge logs: broker connection, incoming/outgoing messages, errors.

Signs of normal operation:

```
Connected to MQTT broker
LXMF message received from ...
Published to MQTT topic message/lxmf/receive
```

#### rnsd

Reticulum daemon logs: interface activity, routes, announces.

#### i2pd

I2P daemon logs: tunnels, peer count, connection errors.

#### dashboard

Dashboard Flask app logs: HTTP requests, API errors.

### SSH equivalent

If the dashboard is unavailable:

```bash
journalctl -u noema_lxmf_bridge -n 100 --no-pager
journalctl -u rnsd -n 100 --no-pager
journalctl -u i2pd -n 50 --no-pager
```

### Freeing up disk space

If the disk is filling up with logs — use **System → Quick Commands → CLEAN LOGS**. This caps the journald size and clears i2pd and syslog logs.
