[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Как это работает?

### Reticulum

Reticulum — это сетевой протокол нового поколения, разработанный Марком Квистом. Он принципиально отличается от привычного интернета:

- Не требует центральных серверов — каждое устройство является узлом сети
- Работает поверх любого канала — WiFi, Ethernet, LoRa, I2P, TCP/IP
- Шифрование по умолчанию — весь трафик зашифрован на уровне протокола
- Адресация по хэшу — адрес узла это криптографический идентификатор, не IP

Представьте себе интернет, в котором нет провайдеров, нет DNS, нет центральных точек отказа. Пакеты находят путь к получателю через любые доступные каналы — хоть через WiFi роутер, хоть через LoRa радио за городом.

NOEMA RNSGate запускает демон `rnsd` — это и есть узел сети Reticulum, который постоянно поддерживает соединения с другими узлами.

### LoRa

LoRa (Long Range) — технология радиосвязи на частотах 433/868/915 МГц с очень малым энергопотреблением и большой дальностью.

Характеристики в типичных условиях:

- Дальность в городе: 1–3 км
- Дальность в поле/на высоте: до 10–20 км
- Скорость передачи: 0.3–50 кбит/с (низкая, но достаточная для сообщений)
- Потребление: микроватты в режиме ожидания

RNode — это устройство на базе чипа SX1262/SX1276, которое подключается к шлюзу по USB и становится LoRa интерфейсом для сети Reticulum. Через него смартфон с Sideband или MeshChat может войти в сеть Reticulum без интернета — просто по радио.

### LXMF

LXMF (Lightweight Extensible Message Format) — протокол обмена сообщениями поверх Reticulum. Это аналог email, но децентрализованный и зашифрованный.

Каждый узел имеет LXMF-адрес — 16-байтный хэш публичного ключа. Сообщения хранятся и пересылаются по принципу store-and-forward: если получатель недоступен прямо сейчас, сообщение будет доставлено когда он появится в сети.

В NOEMA RNSGate Lite есть LXMF Bridge — специальный адрес, на который можно отправить команду из любого LXMF-клиента (Sideband, MeshChat), и шлюз передаст её в MQTT → Home Assistant.

Например, отправляете сообщение "свет" на адрес шлюза — Home Assistant включает свет в комнате. Без интернета, через LoRa.

### MQTT

MQTT (Message Queuing Telemetry Transport) — лёгкий протокол обмена сообщениями для IoT устройств. Работает по принципу publish/subscribe через центральный брокер.

В экосистеме Home Assistant MQTT является стандартом для интеграции устройств. Шлюз подключается к вашему MQTT брокеру (обычно это Mosquitto на сервере HA) и:

- Получает LXMF сообщения из Reticulum сети → публикует их в топик MQTT
- Подписывается на топик MQTT → отправляет ответы обратно в Reticulum

Это создаёт двунаправленный мост между децентрализованной радиосетью и умным домом.

### I2P

I2P (Invisible Internet Project) — анонимная оверлейная сеть, в которой трафик проходит через несколько зашифрованных слоёв и промежуточных узлов, скрывая источник и получателя.

В контексте NOEMA RNSGate I2P используется для соединения двух шлюзов без публичных IP-адресов. Каждый шлюз получает адрес вида `xxx.b32.i2p` — по нему другой шлюз может подключиться анонимно, даже если оба находятся за NAT без проброса портов.

Типичный сценарий: два шлюза в разных городах соединяются через I2P и образуют защищённый канал для Reticulum сети.

### Nomadnet

Nomadnet — это децентрализованная информационная сеть поверх Reticulum. Аналог веба, но без серверов и DNS. Каждый узел может публиковать страницы в формате Micron — простом языке разметки.

Страницы адресуются по хэшу узла:

```
5f3d0144348220d7da85331e1e512cfe:/page/index.mu
```

NOEMA RNSGate Lite автоматически публикует страницу-визитку вашего шлюза, которую можно редактировать прямо из дашборда. Также встроен браузер rBrowser для просмотра страниц других узлов.

---

## English

# How it works

### Reticulum

Reticulum is a next-generation network protocol created by Mark Qvist. It's fundamentally different from the internet you're used to:

- No central servers required — every device is a node in the network
- Works over any channel — WiFi, Ethernet, LoRa, I2P, TCP/IP
- Encryption by default — all traffic is encrypted at the protocol level
- Hash-based addressing — a node's address is a cryptographic identifier, not an IP

Imagine an internet with no providers, no DNS, no central points of failure. Packets find their way to the recipient over any available channel — whether that's a WiFi router or a LoRa radio out in the countryside.

NOEMA RNSGate runs the `rnsd` daemon — this is the Reticulum network node that keeps up connections with other nodes at all times.

### LoRa

LoRa (Long Range) is a radio technology operating at 433/868/915 MHz with very low power consumption and long range.

Typical characteristics:

- Range in the city: 1–3 km
- Range in open terrain / elevated position: up to 10–20 km
- Data rate: 0.3–50 kbit/s (low, but enough for messages)
- Power draw: microwatts in standby

RNode is a device based on the SX1262/SX1276 chip that connects to the gateway via USB and becomes a LoRa interface for the Reticulum network. Through it, a smartphone with Sideband or MeshChat can join the Reticulum network without internet — just over radio.

### LXMF

LXMF (Lightweight Extensible Message Format) is a messaging protocol built on top of Reticulum. Think of it as email, but decentralized and encrypted.

Every node has an LXMF address — a 16-byte hash of its public key. Messages are stored and forwarded using store-and-forward: if the recipient isn't reachable right now, the message will be delivered once they come back online.

NOEMA RNSGate Lite has an LXMF Bridge — a special address you can send a command to from any LXMF client (Sideband, MeshChat), and the gateway forwards it to MQTT → Home Assistant.

For example, send the message "lights" to the gateway's address, and Home Assistant turns on the lights in the room. No internet needed, just LoRa.

### MQTT

MQTT (Message Queuing Telemetry Transport) is a lightweight messaging protocol for IoT devices. It works on a publish/subscribe model through a central broker.

In the Home Assistant ecosystem, MQTT is the standard for device integration. The gateway connects to your MQTT broker (usually Mosquitto on your HA server) and:

- Receives LXMF messages from the Reticulum network → publishes them to an MQTT topic
- Subscribes to an MQTT topic → sends replies back into Reticulum

This creates a two-way bridge between the decentralized radio network and your smart home.

### I2P

I2P (Invisible Internet Project) is an anonymous overlay network where traffic passes through several encrypted layers and intermediate nodes, hiding both the source and the destination.

In NOEMA RNSGate, I2P is used to connect two gateways without public IP addresses. Each gateway gets an address like `xxx.b32.i2p` — another gateway can connect to it anonymously through this address, even if both are behind NAT with no port forwarding.

Typical scenario: two gateways in different cities connect over I2P and form a secure channel for the Reticulum network.

### Nomadnet

Nomadnet is a decentralized information network built on top of Reticulum. Think of it as the web, but without servers or DNS. Every node can publish pages in Micron — a simple markup language.

Pages are addressed by the node's hash:

```
5f3d0144348220d7da85331e1e512cfe:/page/index.mu
```

NOEMA RNSGate Lite automatically publishes an info page for your gateway, which you can edit right from the dashboard. It also includes rBrowser, a built-in browser for viewing other nodes' pages.
