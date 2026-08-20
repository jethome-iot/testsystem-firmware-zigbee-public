# `zbtest-client` — серия измерений на модуле под тестом

Запускает одну серию на устройстве с **клиентской** прошивкой и печатает
результат. Ничего не решает: потери на код возврата не влияют.

## Хелп утилиты

```text
usage: zbtest-client --port PORT [--count N] [--json]

Runs one measurement series on a module carrying the client image
and reports it. Does not judge: loss never changes the exit code.

  -baud int
    	port speed; the firmware compiles 115200 in and cannot be told otherwise (default 115200)
  -count int
    	requests to send, 1..127 (default 10)
  -json
    	emit one JSON object instead of text
  -port string
    	serial device, e.g. /dev/ttyUSB0 (required)
  -timeout duration
    	overall deadline for the series; default 1s + 0.5s per request + 1s
```

## Ключи

| Ключ | По умолчанию | Что задаёт |
| --- | --- | --- |
| `--port` | — | последовательный порт, обязателен. Например `/dev/ttyUSB0`, `/dev/ttyAML2` или путь из `/dev/serial/by-id/` |
| `--count` | `10` | сколько запросов отправить, от 1 до 127. Значение вне диапазона утилита отвергает **до открытия порта** |
| `--json` | выкл. | вместо текста — один JSON-объект на stdout |
| `--timeout` | считается | общий срок серии: `1 с + 0,5 с × count + 1 с`. Задавать вручную нужно редко |
| `--baud` | `115200` | скорость порта. Прошивка компилирует 115200 внутрь и другую скорость не понимает — ключ существует для нештатных случаев |
| `--version` | — | напечатать версию и выйти, не открывая порт |

## Коды возврата

| Код | Значение |
| --- | --- |
| `0` | серия отработала, отчёт на stdout |
| `1` | операционный сбой: порт, рукопожатие, отказ старта, обрыв, короткий отчёт по строкам |
| `2` | на устройстве не клиентская прошивка |
| `3` | никто не ответил на discovery |

`3` не отличает мёртвый сервер от занятого эфира: модуль ищет сервер тремя
попытками с шагом 250 мс, и работающий рядом стенд может перекрыть все три.
Повторите серию прежде, чем считать модуль негодным — см.
[scripting.md](../scripting.md).

## Примеры

```bash
# обычная проверка
zbtest-client --port /dev/ttyUSB0 --count 30

# для скрипта
zbtest-client --port /dev/ttyUSB0 --count 30 --json > result.json

# быстрая проверка, что модуль вообще живой
zbtest-client --port /dev/ttyUSB0 --count 1
```

## Как читать вывод

```text
client node-a028 (0xa028) ch=25 fw=0.3.1+410
server node-0c30 (0x0c30) rssi=-23 lqi=59
seq=1   ack=1 rtt=4.45ms rssi=-23/-17 lqi=59/255
seq=2   ack=1 LOST
seq=3   ack=2 TX_FAILED
OK tx=30 rx=28 acked=29 loss=7% tx_failed=1 rtt=3.59/4.93/9.71ms rssi_client=-23/-23/-23 rssi_server=-17/-17/-17 lqi_client=55/58/60 lqi_server=255/255/255
```

| Строка | Смысл |
| --- | --- |
| `client …` | сам модуль: адрес, канал, версия прошивки |
| `server …` | **кто ответил** и с каким сигналом. На стенде серверов может быть несколько |
| `ack=1` | радиомодуль сервера подтвердил запрос аппаратно, до всякого софта |
| `ack=1 … LOST` | подтвердил, но ответ не дошёл — проблема **приёма** |
| `ack=2 TX_FAILED` | кадр **вообще не вышел в эфир**: занят канал или радио отказало. Это не потеря в эфире |
| `rssi=A/B`, `lqi=A/B` | местное/удалённое: измерено модулем и измерено сервером |
| `loss=` | доля незавершённых запросов, включая `tx_failed` |
| `tx_failed=` | сколько из них не попало в эфир |

**LQI и RTT между чипами не сравнивать** — шкалы и опорные точки разные
(см. [`firmware.md`](../firmware.md)). RSSI в dBm сравнивать можно.
