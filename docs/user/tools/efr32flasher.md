# `efr32flasher` — прошивка модулей EFR32MG21

Пишет `.gbl` в модуль через штатный UART. Ни отладчика, ни программатора
не нужно.

## Команды

```text
usage: efr32flasher <command> --port PORT [options]

commands:
  probe    detect EZSP or bootloader mode
  launch   drive an EZSP adapter into the bootloader
  flash    upload a .gbl image over XMODEM

  --version  print the identity this binary was stamped with
```

Хелп конкретной команды: `efr32flasher <команда> --help`.

## `probe` — что на порту

```text
Usage of efr32flasher probe:
  -baudrate int
    	serial baud rate (default 115200)
  -capture string
    	record the whole serial conversation to FILE (.session)
  -capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetStick Z4'
  -port string
    	serial device, e.g. /dev/ttyUSB0
```

Отвечает, в каком состоянии модуль: приложение (говорит EZSP) или
загрузчик. С этого стоит начинать всегда.

| Вывод | Что значит |
| --- | --- |
| `EZSP adapter detected (protocol version N)` | приложение отвечает по EZSP. Наша прошивка сообщает 8, стоковый EmberZNet — свою версию протокола (EmberZNet 7.4 — 13) |
| `adapter in bootloader mode: …` | модуль в загрузчике, дальше сразу `flash` |
| `EZSP adapter answered RST, but the version handshake failed: …` | модуль отвечает по ASH, но согласовать версию EZSP не удалось; после двоеточия — причина и пришедшие байты. Код возврата 1 |
| `no adapter detected` | на порту не отвечает ни приложение, ни загрузчик. Код возврата 1 |

## `launch` — увести приложение в загрузчик

```text
Usage of efr32flasher launch:
  -baudrate int
    	serial baud rate (default 115200)
  -capture string
    	record the whole serial conversation to FILE (.session)
  -capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetStick Z4'
  -port string
    	serial device, e.g. /dev/ttyUSB0
```

Работает, только если модуль отвечает по EZSP: наша прошивка или стоковый
EmberZNet, например координатор JetHome. Если модуль уже в загрузчике —
команда не нужна, она просто сообщит об этом.

Если ответ на команду запуска загрузчика не пришёл или не читается,
`launch` не сдаётся сразу: модуль мог уже перезагружаться в загрузчик.
Сначала проверяется меню загрузчика, и ошибка печатается, только если
меню так и не появилось.

`failed to launch bootloader: EZSP adapter answered RST, but the version
handshake failed: … -- and no bootloader answered either` значит то же, что
у `probe`: модуль отвечает по ASH, но версию EZSP согласовать не удалось.
Модуль живой — искать надо причину после двоеточия, а не обрыв связи.

## `flash` — записать образ

```text
Usage of efr32flasher flash:
  -baudrate int
    	serial baud rate (default 115200)
  -capture string
    	record the whole serial conversation to FILE (.session)
  -capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetStick Z4'
  -expect-ezsp
    	after the flash, require the image to answer EZSP and report a readable version -- and print it. Without this flag the version is never asked for: a custom image has no useful answer, and the reply proves nothing about the write either way
  -file string
    	firmware image (.gbl)
  -port string
    	serial device, e.g. /dev/ttyUSB0
  -skip-image-check
    	upload even if the file fails the host-side GBL framing check
```

| Ключ | Что делает |
| --- | --- |
| `--file` | образ `.gbl` |
| `--expect-ezsp` | после прошивки спросить у образа версию по EZSP, напечатать её и считать отказ ошибкой. **Без ключа версия не запрашивается вовсе** — кастомный образ на такой вопрос осмысленно не ответит. Проверка «поднялось и отзывается по EZSP» делается в любом случае, это она печатает `new image answered EZSP` |
| `--skip-image-check` | не отбраковывать файл по разбору `.gbl` перед отправкой |
| `--baudrate` | скорость порта; прошивка знает только 115200 |
| `--capture`, `--capture-note` | записать весь обмен в файл `.session` для разбора |

Если записанный образ после перезагрузки ответил на сброс, но не прошёл
согласование версии EZSP, `flash` так и говорит: `the firmware answered
RST but failed the EZSP version handshake -- …` в строке об идентичности,
а с `--expect-ezsp` — ошибкой `image written, but the new firmware failed
the EZSP version handshake: …`. Образ записан и запустился; причина —
после двоеточия.

## Типовой сеанс

```bash
PORT=/dev/ttyUSB0
efr32flasher probe  --port $PORT
efr32flasher launch --port $PORT
efr32flasher flash  --port $PORT --file testsystem_client-efr32mg21.gbl
```

## Если модуль молчит

У JetStick Z4 нет разведённой линии сброса: вытащить, зажать кнопку на
плате, воткнуть — стик стартует в загрузчике, дальше сразу `flash`.

## Прочее

`efr32flasher --version` печатает версию и номер сборки — та же пара,
что стоит в прошивке из этого же релиза.
