# `zbtest-server` — наблюдение за опорным сервером

Показывает, что слышит серверный стик, и сверяет это с его собственными
счётчиками. **Серверу эта утилита не нужна** — он отвечает сам; она
нужна вам, чтобы посмотреть.

## Хелп утилиты

```text
usage: zbtest-server --port PORT [--json]

Watches a reference peer and logs what it hears, until interrupted.
The peer does not need this tool to do its job.

  -baud int
    	port speed; the firmware compiles 115200 in and cannot be told otherwise (default 115200)
  -json
    	emit JSONL -- one object per line -- instead of text
  -port string
    	serial device, e.g. /dev/ttyUSB0 (required)
  -stats-interval duration
    	how often to emit counter totals and per-peer statistics (default 5s)
```

## Ключи

| Ключ | По умолчанию | Что задаёт |
| --- | --- | --- |
| `--port` | — | последовательный порт сервера, обязателен |
| `--json` | выкл. | JSONL: по объекту на строку, удобно для записи в файл |
| `--stats-interval` | `5s` | как часто печатать итоги счётчиков и статистику по узлам |
| `--baud` | `115200` | скорость порта; прошивка знает только её |
| `--version` | — | напечатать версию и выйти |

Утилита работает, пока её не прервут (`^C`).

## Что печатает

```text
server node-0c30 (0x0c30) ch=25 fw=0.2.0+337 — listening, ^C to stop
10:36:01.827  DISCOVER       node-51ee  seq=1    rssi=-58 lqi=255  reply=sent+acked
10:36:04.315  stats  decoded=1 queued=1 sent=1 failed=0 ack=1/1 captured=1 missed=0
10:36:04.315  peer node-51ee  seen=1    discover=1   ping=0    rssi=-58/-58/-58 lqi=255/255/255
```

- Первая строка — **сам сервер**, к которому подключена утилита.
- Строки кадров — что он принял и что с ответом (`reply=sent+acked`).
- `stats` — движение счётчиков радио за интервал.
- `peer` — сводка по каждому услышанному узлу.

`missed` — это **погрешность наблюдателя, а не радио**: почтовый ящик
прошивки хранит один кадр, новый вытесняет старый, и под нагрузкой
утилита видит не всё, что сервер обработал. Счётчики при этом точны.

## Полезное при разборе

Эти счётчики приходят **только с `--json`**: текстовая строка `stats`
печатает укороченный набор.

| Счётчик | О чём говорит |
| --- | --- |
| `tx_failed` | сервер сам не смог выйти в эфир — занятый канал |
| `tx_ack_timeout` | ответ ушёл, подтверждения не было |
| `rx_addr_filtered` | принято чужого трафика (не нам адресовано) — мера занятости эфира |
| `turnaround_max_us` | худшее время «разобрал запрос → поставил ответ в очередь» |

## Пример: записать наблюдение в файл

```bash
zbtest-server --port /dev/ttyUSB0 --json --stats-interval 3s > bench.jsonl
```
