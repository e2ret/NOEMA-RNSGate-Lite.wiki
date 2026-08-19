[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Configs — Редактор конфигурационных файлов

<img width="800" alt="Configs" src="https://github.com/user-attachments/assets/d840750a-3deb-4b75-ba79-a1f92130bbdf" />

Вкладка **CONFIGS** позволяет редактировать все конфигурационные файлы шлюза прямо в браузере, без SSH.

### Режим TEXT

Редактор сырого текста конфига. Вкладки:

#### noema_lxmf_bridge

Конфиг MQTT-моста. Основные параметры:

```ini
[mqtt]
host = 192.168.1.100    # IP вашего MQTT брокера
port = 1883
username = mqtt          # логин
password = yourpassword  # пароль
```

После нажатия **SAVE** сервис перезапускается автоматически. Статус подключения отображается в метриках: **MQTT BROKER: OK**.

#### nomadnet

Конфигурация узла Nomadnet: имя, описание, параметры хранения.

#### reticulum

Конфигурация сети Reticulum: интерфейсы, LoRa параметры, TCP соединения.

Пример добавления TCP-интерфейса вручную:

```ini
[[Public Node]]
  type = TCPClientInterface
  enabled = yes
  target_host = rmap.world
  target_port = 4242
```

### Режим RETICULUM FORM

Визуальный редактор конфига Reticulum. Разделён на два раздела:

#### Основные параметры

- `enable_transport` — включить транзит пакетов через шлюз
- `share_instance` — разрешить подключение локальных приложений
- Порты shared instance

#### Интерфейсы (INTERFACES)

Карточки интерфейсов в два столбца. Для каждого доступно редактирование всех параметров.

**Кнопки:**

- **+ ADD INTERFACE** — добавить новый интерфейс с выбором типа (TCP, RNode, Auto и др.)
- **DELETE** — пометить интерфейс для удаления (применяется при сохранении)
- **SAVE & RESTART** — сохранить конфиг и перезапустить rnsd

### Расположение файлов

```
/etc/noema/bridge.cfg          — конфиг noema_lxmf_bridge
~/.reticulum/config            — конфиг Reticulum
~/.nomadnetwork/config         — конфиг Nomadnet
```

---

## English

# Configs — Configuration file editor

<img width="800" alt="Configs" src="https://github.com/user-attachments/assets/d840750a-3deb-4b75-ba79-a1f92130bbdf" />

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
