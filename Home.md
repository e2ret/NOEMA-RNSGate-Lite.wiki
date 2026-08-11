<html><head></head><body><h1>NOEMA RNSGate Lite — Документация</h1>
<p><img src="https://img3.teletype.in/files/6e/97/6e97ea8b-5179-4012-a61a-136689de9c1c.png" alt="NOEMA RNSGate Lite"></p>
<p>NOEMA RNSGate Lite — компактный шлюз, объединяющий децентрализованные технологии связи в одном устройстве с удобным веб-интерфейсом управления.</p>
<h2>Навигация</h2>

Страница | Описание
-- | --
[[Services]] | Управление сервисами
[[Configs]] | Редактор конфигурационных файлов
[[Addresses]] | Все адреса шлюза
[[Monitor]] | Мониторинг LXMF и интерфейсов
[[RNode]] | Телеметрия LoRa
[[Network]] | Публичные узлы и диагностика
[[I2P]] | Анонимная сеть
[[Nomadnet]] | Страницы и скрипты
[[Chat]] | Встроенный P2P чат
[[Logs]] | Журналы сервисов
[[System]] | Резервное копирование, обновления, сброс


<h2>Home Assistant интеграция</h2>
<p>Для мониторинга шлюза прямо из Home Assistant доступна отдельная интеграция с Lovelace карточкой:</p>
<p><strong><a href="https://github.com/e2ret/NOEMA-RNSGate-HA">→ NOEMA RNSGate HA Integration</a></strong></p>
<p>Что даёт интеграция:</p>
<ul>
<li>Метрики CPU, RAM, диск, температура в HA</li>
<li>Статус всех сервисов шлюза</li>
<li>Кнопки перезапуска сервисов</li>
<li>Адреса LXMF Bridge, I2P, Nomadnet как сенсоры</li>
<li>Автоматическая Lovelace карточка</li>
</ul>
<h2>Быстрый старт</h2>
<ol>
<li>Подключите шлюз к роутеру по Ethernet</li>
<li>Подайте питание, подождите 30–60 секунд</li>
<li>Откройте <code>http://IP_ШЛЮЗА:8081</code></li>
<li>SSH: <code>ssh root@noema.local</code> (пароль по умолчанию: <code>1234</code>)</li>
</ol>
<h2>Важно</h2>
<blockquote>
<p>⚠️ Устройство предназначено для технически подготовленных пользователей. Необходимо понимание основ: Linux, TCP/IP, MQTT, базовое администрирование. Проект распространяется как есть, без гарантий работоспособности.</p>

## Обсуждение

[→ Telegram канал](https://t.me/reticulum_belgorod/70)