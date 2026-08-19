[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Services — Управление сервисами

<img width="800" alt="Services" src="https://github.com/user-attachments/assets/0121909c-914b-495b-ad66-a3a5c46f4ee5" />

Вкладка **SERVICES** — главная панель управления. Показывает состояние всех сервисов шлюза в реальном времени.

### Метрики системы

В верхней полосе отображаются ключевые показатели (обновление каждые 10 секунд):

| Метрика | Описание | Цвет |
|---------|----------|------|
| CPU | Загрузка процессора | 🟢 <60% / 🟠 60–85% / 🔴 >85% |
| RAM | Использование памяти | 🟢 <70% / 🟠 70–85% / 🔴 >85% |
| DISK | Использование диска | 🟢 <75% / 🟠 75–90% / 🔴 >90% |
| TEMP | Температура CPU | 🟢 <50°C / 🟠 50–70°C / 🔴 >70°C |
| MQTT BROKER | Статус подключения к MQTT | OK / ERR |
| LXMF SENT | Отправлено LXMF сообщений | — |
| LXMF RECEIVED | Получено LXMF сообщений | — |

### Сервисы

| Сервис | Описание |
|--------|----------|
| **noema_lxmf_bridge** | Мост LXMF ↔ MQTT. Основной рабочий сервис |
| **rnsd** | Демон Reticulum. Ядро всей системы |
| **i2pd** | Демон I2P. Анонимная сеть |
| **nomadnet** | Узел Nomadnet. Публикация страниц |
| **rbrowser** | Встроенный браузер Nomadnet |

### Кнопки управления

- **START** — запустить остановленный сервис
- **STOP** — остановить сервис
- **RESTART** — перезапустить сервис
- **RESTART ALL** — перезапустить все сервисы в правильном порядке

### Топология сети

Ниже метрик отображается анимированная схема Reticulum-сети с активными интерфейсами и их состоянием.

---

## English

# Services — Service management

<img width="800" alt="Services" src="https://github.com/user-attachments/assets/0121909c-914b-495b-ad66-a3a5c46f4ee5" />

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
