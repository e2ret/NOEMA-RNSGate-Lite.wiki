[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Monitor — Мониторинг

<img width="800" alt="Monitor" src="https://github.com/user-attachments/assets/f2012e16-6a2e-4198-9c8e-05f181b173d0" />

Вкладка **MONITOR** отображает входящие и исходящие LXMF сообщения и состояние сетевых интерфейсов Reticulum в реальном времени.

### LXMF Messages

Журнал сообщений. Отображает:

- Направление (входящее / исходящее)
- Адрес отправителя / получателя
- Текст сообщения (первые символы)
- Время получения/отправки

**Кнопки:**

- **↻ Refresh** — ручное обновление журнала
- **CLEAR** — очистить отображение журнала

### RNS Interfaces

Список активных интерфейсов Reticulum с статистикой трафика. Обновляется каждые 10 секунд.

Показатели для каждого интерфейса:

| Показатель | Описание |
|------------|----------|
| **Status** | Активен / неактивен |
| **TX** | Передано байт |
| **RX** | Получено байт |
| **Bitrate** | Текущая скорость |

Типичные интерфейсы:

- **Shared Instance** — подключение локальных приложений
- **AutoInterface** — автообнаружение узлов в локальной сети (UDP multicast)
- **TCPServer** — входящие TCP соединения (порт 4242)
- **TCPClient** — исходящие соединения к публичным узлам
- **RNodeInterface** — LoRa интерфейс через RNode
- **I2PInterface** — туннель через I2P

### Использование

Для диагностики соединений проверяйте ненулевые значения TX/RX на ключевых интерфейсах. Если RX долго равен 0 на TCPClient — узел недоступен или интерфейс упал.

---

## English

# Monitor

<img width="800" alt="Monitor" src="https://github.com/user-attachments/assets/f2012e16-6a2e-4198-9c8e-05f181b173d0" />

The **MONITOR** tab shows incoming and outgoing LXMF messages and the state of Reticulum network interfaces in real time.

### LXMF Messages

Message log. Shows:

- Direction (incoming / outgoing)
- Sender / recipient address
- Message text (first characters)
- Time received/sent

**Buttons:**

- **↻ Refresh** — manually refresh the log
- **CLEAR** — clear the log display

### RNS Interfaces

List of active Reticulum interfaces with traffic stats. Refreshes every 10 seconds.

Metrics for each interface:

| Metric | Description |
|--------|-------------|
| **Status** | Active / inactive |
| **TX** | Bytes transmitted |
| **RX** | Bytes received |
| **Bitrate** | Current rate |

Typical interfaces:

- **Shared Instance** — local app connections
- **AutoInterface** — auto-discovery of nodes on the local network (UDP multicast)
- **TCPServer** — incoming TCP connections (port 4242)
- **TCPClient** — outgoing connections to public nodes
- **RNodeInterface** — LoRa interface via RNode
- **I2PInterface** — tunnel over I2P

### Usage

For diagnosing connections, check for non-zero TX/RX values on key interfaces. If RX stays at 0 on a TCPClient for a while, the node is unreachable or the interface is down.
