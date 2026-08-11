<html><head></head><body><h1>System — Система и обслуживание</h1>

<img width="800" src="https://github.com/user-attachments/assets/33550331-2b2f-45cd-b698-b4c3f1f9efb4" />

<p>Вкладка <strong>SYSTEM</strong> содержит инструменты обслуживания, обновления компонентов и управления резервными копиями.</p>
<h2>Versions — Версии компонентов</h2>
<p>Таблица установленных и актуальных версий:</p>

Компонент | Описание
-- | --
Python | Версия интерпретатора
RNS | Reticulum Network Stack
LXMF | Протокол сообщений
lxmfy | Фреймворк LXMF-ботов
nomadnet | Узел Nomadnet
paho-mqtt | MQTT клиент
Flask | Веб-фреймворк дашборда

</body></html># System — Система и обслуживание

Вкладка **SYSTEM** содержит инструменты обслуживания, обновления компонентов и управления резервными копиями.

## Versions — Версии компонентов

Таблица установленных и актуальных версий:

| Компонент | Описание |
|-----------|----------|
| Python | Версия интерпретатора |
| RNS | Reticulum Network Stack |
| LXMF | Протокол сообщений |
| lxmfy | Фреймворк LXMF-ботов |
| nomadnet | Узел Nomadnet |
| paho-mqtt | MQTT клиент |
| Flask | Веб-фреймворк дашборда |

При наличии обновления — кнопка **UPDATE**. При отсутствии компонента — **INSTALL**. Обновление выполняется без SSH.

## Chat Settings — Настройки чата

| Настройка | Описание |
|-----------|----------|
| Max messages per contact | Максимум сообщений в истории на контакт |
| Max files MB | Максимальный суммарный размер вложений |
| Notification sound | Звук уведомления о новом сообщении (Default, Double beep, High, Low, Bell, Off) |
| Volume | Громкость уведомления 0–100% |

**Кнопки:**
- **Save limits** — сохранить лимиты
- **Clean files now** — удалить файлы сверх лимита
- **Clear all history** — очистить всю историю чатов и файлы

## Telegram Notifications — Уведомления в Telegram

Шлюз может отправлять уведомления в Telegram при получении входящих сообщений.

### Настройка

1. Создайте бота через [[@BotFather](https://t.me/BotFather)](https://t.me/BotFather) → получите **Bot Token**
2. Узнайте свой **Chat ID** через [[@userinfobot](https://t.me/userinfobot)](https://t.me/userinfobot)
3. Введите токен и chat_id в поля → нажмите **Save**
4. Нажмите **Test** — должно прийти тестовое сообщение

### Источники уведомлений

| Чекбокс | Описание |
|---------|----------|
| **LXMF Bridge messages** | Уведомления при сообщениях на адрес LXMF Bridge (бота) |
| **Chat messages** | Уведомления при сообщениях в личный чат шлюза (NOEMA Chat) |

## Quick Commands — Быстрые команды

Выполнение команд без SSH:

| Команда | Описание |
|---------|----------|
| **PORTS** | Список подключённых USB устройств (`lsusb`, `ls /dev/ttyUSB*`) |
| **RNSTATUS** | Статус всех интерфейсов Reticulum |
| **RESTART RNSD** | Перезапустить Reticulum |
| **RESTART LXMF** | Перезапустить LXMF Bridge |
| **MEMORY** | Использование оперативной памяти |
| **UPTIME** | Время работы системы |
| **CLEAN LOGS** | Очистить системные логи |
| **⬆ UPDATE NOEMA** | Обновить шлюз из GitHub и перезапустить сервисы |

### Update NOEMA

Кнопка **⬆ UPDATE NOEMA** выполняет:
1. `git pull` — скачивает последние изменения из репозитория
2. Обновляет Python-зависимости
3. Перезапускает сервисы dashboard, noema_lxmf_bridge, rnsd

Если в заголовке дашборда появился оранжевый бейдж **⬆ UPDATE** — доступна новая версия. Клик по бейджу запускает обновление.

## Backup & Restore — Резервное копирование

### Что входит в Backup

| Категория | Файлы |
|-----------|-------|
| **configs** | reticulum.cfg, noema_bridge.cfg, nomadnet.cfg, i2p tunnels |
| **identity** | lxmf identity, reticulum identity, i2p router keys, tunnel keys, rns destinations, chat lxmf identity |
| **pages** | Все .mu файлы Nomadnet |
| **scripts** | Все .py и .sh скрипты |
| **data** | chat_history, chat_contacts, chat_files, monitored_nodes |

### Создание backup

Нажмите **DOWNLOAD BACKUP** — скачается архив `noema_backup_YYYYMMDD_HHMMSS.zip`.

### Восстановление из backup

1. Нажмите **RESTORE FROM BACKUP**
2. Выберите архив `.zip`
3. Нажмите **UPLOAD**
4. Перезагрузите устройство

После восстановления все адреса шлюза, история чата, страницы и скрипты восстанавливаются в исходное состояние.

> ✅ Backup сохраняет все криптографические ключи — после восстановления адреса шлюза остаются прежними.

## System — Управление устройством

| Действие | Описание |
|----------|----------|
| **Restart Dashboard** | Перезапустить только веб-приложение |
| **Reboot Device** | Перезагрузить устройство целиком |
| **Reset All Identity** | Сбросить все криптографические ключи |

### Reset All Identity

Удаляет все идентификаторы шлюза. Используйте перед продажей или передачей устройства.

**Что удаляется:**
- LXMF ключи (bridge и chat)
- Reticulum identity
- I2P ключи (router + tunnel)
- Nomadnet identity
- История чата и контакты

**Что сохраняется:**
- Конфиги MQTT и Reticulum
- Страницы Nomadnet (.mu файлы)
- Скрипты

> ⚠️ **Необратимо.** После сброса устройство получит новые адреса. Сделайте Backup заранее.

## Устранение неполадок

| Проблема | Решение |
|----------|---------|
| LoRa не определяется | Quick Commands → PORTS, проверьте USB кабель |
| MQTT BROKER: ERR | Проверьте IP брокера в [[Configs]], логин и пароль |
| Сервис упал | [[Logs]] → выберите сервис, или `journalctl -u имя_сервиса -n 50` |
| Нет маршрута к контакту | Quick Commands → RESTART RNSD, подождите 30–60 сек |
| Dashboard не открывается | `systemctl restart dashboard` |
| I2P нестабилен | Норма первые 5–10 минут после запуска |
| Забыл IP шлюза | Список клиентов роутера, или `ping noema.local` |
| Telegram не отправляет | Проверьте токен и chat_id, нажмите Test в настройках |
| Нет уведомления об обновлении | Шлюз проверяет GitHub каждые 5 минут |