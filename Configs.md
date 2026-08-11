# Configs — Редактор конфигурационных файлов

<img width="800" src="https://github.com/user-attachments/assets/ad4e66ed-d08a-4c46-82d7-04c45c82a24b" />

Вкладка **CONFIGS** позволяет редактировать все конфигурационные файлы шлюза прямо в браузере, без SSH.

## Режим TEXT

Редактор сырого текста конфига. Вкладки:

### noema_lxmf_bridge

Конфиг MQTT-моста. Основные параметры:

```ini
[mqtt]
host = 192.168.1.100    # IP вашего MQTT брокера
port = 1883
username = mqtt          # логин
password = yourpassword  # пароль
```

После нажатия **SAVE** сервис перезапускается автоматически. Статус подключения отображается в метриках: **MQTT BROKER: OK**.

### nomadnet

Конфигурация узла Nomadnet: имя, описание, параметры хранения.

### reticulum

Конфигурация сети Reticulum: интерфейсы, LoRa параметры, TCP соединения.

Пример добавления TCP-интерфейса вручную:

```ini
[[Public Node]]
  type = TCPClientInterface
  enabled = yes
  target_host = rmap.world
  target_port = 4242
```

## Режим RETICULUM FORM

Визуальный редактор конфига Reticulum. Разделён на два раздела:

### Основные параметры

- `enable_transport` — включить транзит пакетов через шлюз
- `share_instance` — разрешить подключение локальных приложений
- Порты shared instance

### Интерфейсы (INTERFACES)

Карточки интерфейсов в два столбца. Для каждого доступно редактирование всех параметров.

**Кнопки:**
- **+ ADD INTERFACE** — добавить новый интерфейс с выбором типа (TCP, RNode, Auto и др.)
- **DELETE** — пометить интерфейс для удаления (применяется при сохранении)
- **SAVE & RESTART** — сохранить конфиг и перезапустить rnsd

## Расположение файлов

```
/etc/noema/bridge.cfg          — конфиг noema_lxmf_bridge
~/.reticulum/config            — конфиг Reticulum
~/.nomadnetwork/config         — конфиг Nomadnet
```
