[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# RNode — LoRa интерфейс

<img width="800" alt="RNode" src="https://github.com/user-attachments/assets/3dfd34b0-9269-444d-a012-68f6ab6d204f" />

Вкладка **RNODE** отображает телеметрию подключённого LoRa-устройства (RNode) и позволяет настроить параметры радиоканала.

### Телеметрия

| Показатель | Описание |
|------------|----------|
| **Airtime** | Процент занятости канала передачей |
| **Channel Load** | Загрузка канала (включая чужие передачи) |
| **Noise Floor** | Уровень шума в дБм. Чем ниже — тем лучше позиция антенны |
| **RSSI** | Уровень принятого сигнала |
| **SNR** | Отношение сигнал/шум |
| **Rate** | Текущая скорость передачи данных |
| **Traffic** | Статистика трафика |

Графики обновляются каждые 10 секунд.

### Подключение RNode по USB

RNode подключается к шлюзу по USB. Для определения порта используйте **System → Quick Commands → PORTS** или через SSH:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### Подключение RNode по WiFi

Поддерживаемые платы: **Heltec LoRa32 v3**, **Heltec LoRa32 v4** (ESP32-S3).

> ⚠️ Heltec v2 поддерживает только USB — WiFi в прошивке RNode недоступен.

Настройка WiFi режима:

```bash
rnodeconf /dev/ttyACM0 -N
rnodeconf /dev/ttyACM0 --wifi sta --ssid ИМЯ_СЕТИ --psk ПАРОЛЬ
```

После настройки отключите USB и подключите питание от зарядника. RNode подключится к WiFi. Найдите его IP в списке клиентов роутера.

В конфиге Reticulum ([[Configs]]) добавьте интерфейс:

```ini
[[RNode-WiFi]]
  type = RNodeInterface
  enabled = yes
  port = tcp://IP_RNODE
  frequency = 869525000
  bandwidth = 125000
  txpower = 17
  spreadingfactor = 9
  codingrate = 8
```

> ⚠️ WiFi сеть должна быть 2.4 ГГц. ESP32 не поддерживает 5 ГГц.

### Параметры LoRa

#### Frequency (частота)

В России для нелицензируемого использования: **433 МГц** и **868–869 МГц**.

Рекомендуемое значение для 868 МГц: `869525000` (центр диапазона).

#### Bandwidth (полоса пропускания)

| Значение | Дальность | Скорость |
|----------|-----------|----------|
| 125000 | максимальная | низкая |
| 250000 | средняя | средняя |
| 500000 | минимальная | высокая |

#### Spreading Factor (SF 7–12)

| SF | Дальность | Скорость |
|----|-----------|----------|
| 7 | минимальная | максимальная |
| 9 | баланс | баланс |
| 12 | максимальная | минимальная |

#### TX Power (мощность, дБм)

Максимум зависит от чипа и местного законодательства. Для SX1262 обычно 17–22 дБм.

### Диагностика по телеметрии

- **Высокий Noise Floor** (>-90 дБм) — помехи, попробуйте сменить частоту или переместить антенну
- **Высокий Airtime** (>50%) — канал перегружен, рассмотрите смену частоты
- **RSSI < -120 дБм** — слабый сигнал, нужна антенна с лучшим усилением или позицией

---

## English

# RNode — LoRa interface

<img width="800" alt="RNode" src="https://github.com/user-attachments/assets/3dfd34b0-9269-444d-a012-68f6ab6d204f" />

The **RNODE** tab shows telemetry from the connected LoRa device (RNode) and lets you configure the radio channel parameters.

### Telemetry

| Metric | Description |
|--------|--------------|
| **Airtime** | Percentage of channel time occupied by transmission |
| **Channel Load** | Channel load (including other traffic) |
| **Noise Floor** | Noise level in dBm. Lower is better for antenna positioning |
| **RSSI** | Received signal strength |
| **SNR** | Signal-to-noise ratio |
| **Rate** | Current data transfer rate |
| **Traffic** | Traffic statistics |

Charts refresh every 10 seconds.

### Connecting RNode via USB

RNode connects to the gateway via USB. To find the port, use **System → Quick Commands → PORTS** or over SSH:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### Connecting RNode via Wi-Fi

Supported boards: **Heltec LoRa32 v3**, **Heltec LoRa32 v4** (ESP32-S3).

> ⚠️ Heltec v2 only supports USB — Wi-Fi isn't available in the RNode firmware for it.

Wi-Fi mode setup:

```bash
rnodeconf /dev/ttyACM0 -N
rnodeconf /dev/ttyACM0 --wifi sta --ssid NETWORK_NAME --psk PASSWORD
```

After setup, disconnect USB and power it from a charger. RNode will connect to Wi-Fi. Find its IP in your router's client list.

In the Reticulum config ([[Configs]]), add the interface:

```ini
[[RNode-WiFi]]
  type = RNodeInterface
  enabled = yes
  port = tcp://RNODE_IP
  frequency = 869525000
  bandwidth = 125000
  txpower = 17
  spreadingfactor = 9
  codingrate = 8
```

> ⚠️ The Wi-Fi network must be 2.4 GHz. ESP32 doesn't support 5 GHz.

### LoRa parameters

#### Frequency

In Russia, license-free bands are **433 MHz** and **868–869 MHz**.

Recommended value for 868 MHz: `869525000` (band center).

#### Bandwidth

| Value | Range | Speed |
|-------|-------|-------|
| 125000 | maximum | low |
| 250000 | medium | medium |
| 500000 | minimum | high |

#### Spreading Factor (SF 7–12)

| SF | Range | Speed |
|----|-------|-------|
| 7 | minimum | maximum |
| 9 | balanced | balanced |
| 12 | maximum | minimum |

#### TX Power (dBm)

Maximum depends on the chip and local regulations. For SX1262, typically 17–22 dBm.

### Diagnosing from telemetry

- **High Noise Floor** (>-90 dBm) — interference; try changing frequency or repositioning the antenna
- **High Airtime** (>50%) — channel is congested, consider changing frequency
- **RSSI < -120 dBm** — weak signal, needs an antenna with better gain or positioning
