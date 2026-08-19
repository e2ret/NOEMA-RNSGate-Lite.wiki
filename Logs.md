[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Logs — Журналы сервисов

<img width="800" alt="Logs" src="https://github.com/user-attachments/assets/7bc50f78-e730-4c37-a136-94a9d60695b0" />

Вкладка **LOGS** отображает журналы системных сервисов без необходимости SSH.

### Управление

| Элемент | Описание |
|---------|----------|
| Выбор сервиса | noema_lxmf_bridge, rnsd, nomadnet, dashboard, rbrowser |
| **↻ Refresh** | Ручное обновление журнала |
| **Auto** | Автообновление каждые 3 секунды |
| **Clear view** | Очистить отображение (журнал на диске не удаляется) |

### Что смотреть

#### noema_lxmf_bridge

Логи MQTT-моста: подключение к брокеру, входящие/исходящие сообщения, ошибки.

Признаки нормальной работы:

```
Connected to MQTT broker
LXMF message received from ...
Published to MQTT topic message/lxmf/receive
```

#### rnsd

Логи демона Reticulum: активность интерфейсов, маршруты, анонсы.

#### i2pd

Логи I2P демона: туннели, количество peers, ошибки подключения.

#### dashboard

Логи Flask-приложения дашборда: HTTP запросы, ошибки API.

### Аналог через SSH

Если дашборд недоступен:

```bash
journalctl -u noema_lxmf_bridge -n 100 --no-pager
journalctl -u rnsd -n 100 --no-pager
journalctl -u i2pd -n 50 --no-pager
```

### Очистка дискового пространства

Если диск заполнен логами — используйте **System → Quick Commands → CLEAN LOGS**. Это ограничивает размер journald, очищает логи i2pd и syslog.

---

## English

# Logs — Service logs

<img width="800" alt="Logs" src="https://github.com/user-attachments/assets/7bc50f78-e730-4c37-a136-94a9d60695b0" />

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
