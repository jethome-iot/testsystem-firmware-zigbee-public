# Quick-start: модуль EFR32MG21 под тестом

Модуль под тестом несёт **клиентскую** прошивку. Он сам находит сервер,
сам гоняет серию и отдаёт результат по UART.

Нужен работающий [опорный сервер](quickstart-server.md) в зоне
слышимости.

## 1. Скачать утилиты и прошивку

```bash
REL=https://github.com/jethome-iot/testsystem-firmware-zigbee-public/releases/latest/download
ARCH=$(uname -m); case $ARCH in x86_64) A=amd64;; aarch64) A=arm64;; esac

curl -fsSLO $REL/efr32flasher-linux-$A
curl -fsSLO $REL/zbtest-client-linux-$A
curl -fsSLO $REL/testsystem_client-efr32mg21.gbl
curl -fsSLO $REL/testsystem_client-efr32mg21.gbl.sha256

sha256sum -c testsystem_client-efr32mg21.gbl.sha256

chmod +x efr32flasher-linux-$A zbtest-client-linux-$A
sudo mv efr32flasher-linux-$A /usr/local/bin/efr32flasher
sudo mv zbtest-client-linux-$A /usr/local/bin/zbtest-client
```

## 2. Прошить

```bash
PORT=/dev/ttyUSB0

efr32flasher launch --port $PORT                                   # приложение → загрузчик
efr32flasher flash  --port $PORT --file testsystem_client-efr32mg21.gbl
```

Выбор образа за вами: `testsystem_client-…` на устройство под тестом,
`testsystem_server-…` только на опорный стик.

## 3. Прогнать серию

```bash
zbtest-client --port $PORT --count 30
```

```text
client node-a028 (0xa028) ch=25 fw=0.3.1+410
server node-0c30 (0x0c30) rssi=-23 lqi=59
seq=1   ack=1 rtt=4.45ms rssi=-23/-17 lqi=59/255
...
OK tx=30 rx=30 acked=30 loss=0% tx_failed=0 rtt=3.59/4.93/9.71ms rssi_client=-23/-23/-23 rssi_server=-17/-17/-17 lqi_client=55/58/60 lqi_server=255/255/255
```

Как читать:

- `client …` — сам модуль: адрес, канал, версия прошивки.
- `server …` — **кто ответил**. На стенде серверов может быть
  несколько; сравнивать между собой можно только серии с одним и тем же
  сервером.
- `rssi=A/B` и `lqi=A/B` в строке запроса — **местное/удалённое**: что
  измерил модуль на ответе и что измерил сервер на запросе.
- `loss=` — общая доля незавершённых запросов, `tx_failed=` — сколько
  из них **вообще не вышло в эфир** (занятый канал). Если потери равны
  `tx_failed`, антенна ни при чём: канал был занят.

Утилита ничего не решает: `loss` на код возврата не влияет — потери учитывает тот, кто её запускает.

## 4. Если сервер не нашёлся

```text
FAIL no_server: nothing answered discovery
```

Код возврата `3`. Проверьте, что сервер запитан и в зоне слышимости, и
что он на канале 25.

---

Дальше: [встроить в скрипт](scripting.md) ·
[все ключи `zbtest-client`](tools/zbtest-client.md)
