# `cc2652flasher` — прошивка и чтение модулей CC2652P1

Работает через ROM-загрузчик TI. В отличие от EFR32, попасть в этот
загрузчик программно нельзя: нужен BOOT — кнопкой или линией GPIO.

## Общий вид и общие ключи

```text
usage: cc2652flasher [command] --port PORT [options]

commands:
  probe   read-only round: identity words and a device CRC32 (the default)
  dump    read the whole flash to a file, verified by the device's own CRC32
  flash   write a full-flash image, after the role gate and the BL_CONFIG check

A bare invocation runs probe. `cc2652flasher <command> --help`
shows that command's full flag set; the shared flags are:

options:
  --baudrate int
    	serial baud rate
    	(default 115200)
  --boot-gpio int
    	sysfs GPIO number of BOOT (active low: 0 selects the ROM backdoor)
    	(default 521)
  --capture string
    	record the whole serial conversation to FILE (.session)
  --capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetHub J80'
  --enter string
    	how the part gets into its ROM bootloader before the round:
    	none   it is already there -- plug a USB stick in with BOOT held,
    	or use whatever the board provides (the default: this tool
    	touches nothing it was not told to touch)
    	gpio   drive RESET and BOOT over sysfs, the J80's wiring, using the
    	--reset-gpio and --boot-gpio numbers below; Linux only
    	(default none)
  --port string
    	serial device, e.g. /dev/ttyAML2
  --reset-gpio int
    	sysfs GPIO number of RESET (active high: 1 resets, 0 runs)
    	(default 518)

  --version  print the identity this binary was stamped with
```

## Вход в загрузчик: `--enter`

По умолчанию `none` — **утилита не трогает никаких линий**, пока её об
этом не попросили. Это сознательно: флешер, который сам дёргает GPIO,
однажды сбросит плату, которую никто не просил сбрасывать.

| Значение | Когда |
| --- | --- |
| `none` (по умолчанию) | стик уже в загрузчике: воткнут с зажатой кнопкой BOOT |
| `gpio` | плата с разведёнными линиями; утилита сама дёрнет RESET и BOOT по sysfs. Только Linux |

Полярность (по умолчанию — распиновка J80): **RESET `gpio518` активен
высоким** (1 — сброс, 0 — работа), **BOOT `gpio521` активен низким**
(0 — вход в загрузчик). Для другой платы задайте `--reset-gpio` и
`--boot-gpio`.

**USB-стик: одно втыкание — одна команда.** Пин BOOT читается только в
момент сброса; закрытие порта возвращает чип в прошивку. `dump`, а
затем `flash` без повторного втыкания не сработает.

## `probe` — прочитать, ничего не меняя

Команда по умолчанию: печатает идентификаторы чипа, заводской IEEE-адрес
и CRC32 диапазона, посчитанный **самим устройством**. Диапазон
задаётся `--crc-addr` и `--crc-size` (по умолчанию весь образ,
`0x58000`).

## `dump` — вычитать флеш в файл

```text
usage: cc2652flasher dump --port PORT --out FILE [options]

read the whole flash to a file, verified by the device's own CRC32

options:
  --addr string
    	start address of the dump (accepts 0x hex)
    	(default 0x0)
  --baudrate int
    	serial baud rate
    	(default 115200)
  --boot-gpio int
    	sysfs GPIO number of BOOT (active low: 0 selects the ROM backdoor)
    	(default 521)
  --capture string
    	record the whole serial conversation to FILE (.session)
  --capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetHub J80'
  --enter string
    	how the part gets into its ROM bootloader before the round:
    	none   it is already there -- plug a USB stick in with BOOT held,
    	or use whatever the board provides (the default: this tool
    	touches nothing it was not told to touch)
    	gpio   drive RESET and BOOT over sysfs, the J80's wiring, using the
    	--reset-gpio and --boot-gpio numbers below; Linux only
    	(default none)
  --out string
    	write the dump to FILE (required)
  --port string
    	serial device, e.g. /dev/ttyAML2
  --reset-gpio int
    	sysfs GPIO number of RESET (active high: 1 resets, 0 runs)
    	(default 518)
  --size string
    	length of the dump; the default is the whole flash bank (accepts 0x hex)
    	(default 0x58000)

  --version  print the identity this binary was stamped with
```

Файл сохраняется только если сошёлся CRC32 от устройства.

## `flash` — записать образ

```text
usage: cc2652flasher flash --port PORT --image FILE [options]

write a full-flash image, after the role gate and the BL_CONFIG check

options:
  --baudrate int
    	serial baud rate
    	(default 115200)
  --boot-gpio int
    	sysfs GPIO number of BOOT (active low: 0 selects the ROM backdoor)
    	(default 521)
  --capture string
    	record the whole serial conversation to FILE (.session)
  --capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetHub J80'
  --enter string
    	how the part gets into its ROM bootloader before the round:
    	none   it is already there -- plug a USB stick in with BOOT held,
    	or use whatever the board provides (the default: this tool
    	touches nothing it was not told to touch)
    	gpio   drive RESET and BOOT over sysfs, the J80's wiring, using the
    	--reset-gpio and --boot-gpio numbers below; Linux only
    	(default none)
  --image string
    	image to write: the full-flash flat binary (exactly 0x58000 bytes based
    	at 0x0) or Intel HEX covering the same range, e.g. the vendor's factory
    	firmware; detected by content, not extension (required)
  --port string
    	serial device, e.g. /dev/ttyAML2
  --reset-gpio int
    	sysfs GPIO number of RESET (active high: 1 resets, 0 runs)
    	(default 518)

  --version  print the identity this binary was stamped with
```

Порядок работы: **роль → CCFG → стирание банка → запись → CRC**.

- **Роль.** Образ должен быть клиентским. Файл без нашего штампа
  (заводская прошивка вендора) не отвергается, но громко объявляется:
  `flashing a FOREIGN image; the role gate does not apply`.
- **CCFG.** Образ, который отключил бы ROM-загрузчик, отвергается: иначе
  модуль прошился бы один раз и остался без последовательного
  восстановления.
- **Запись.** Пустые участки не пишутся, а сходящийся CRC всего образа
  и доказывает, что они действительно стёрты.
- **Формат образа.** Плоский бинарник ровно `0x58000` байт от адреса
  `0x0` либо Intel HEX на тот же диапазон; определяется по содержимому,
  а не по расширению.

## Типовой сеанс

```bash
PORT=/dev/ttyAML2

# плата с GPIO (J80)
cc2652flasher probe --port $PORT --enter gpio
cc2652flasher flash --port $PORT --enter gpio --image testsystem_client-cc2652p1.bin

# USB-стик: воткнуть с зажатым BOOT, затем
cc2652flasher flash --port /dev/ttyUSB0 --image testsystem_client-cc2652p1.bin
```

## Запись обмена

`--capture FILE.session` сохраняет весь диалог с устройством, а
`--capture-note` добавляет строку происхождения в шапку файла:

```bash
cc2652flasher probe --port $PORT --capture probe.session \
    --capture-note "device='JetHub J80'"
```
