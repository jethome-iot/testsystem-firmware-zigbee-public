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
    	BOOT in the deprecated global sysfs numbering, same rule
    	(default 521)
  --boot-line uint
    	BOOT line offset on --gpiochip (active low: 0 selects the ROM backdoor)
    	(default 9)
  --capture string
    	record the whole serial conversation to FILE (.session)
  --capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetHub J80'
  --enter string
    	how the part gets into its ROM bootloader before the round:
    	none   it is already there -- plug a USB stick in with BOOT held,
    	or use whatever the board provides (the default: this tool
    	touches nothing it was not told to touch)
    	gpioh1 drive RESET and BOOT yourself, the H1/J80's wiring: the
    	GPIO character device if the kernel has it, /sys/class/gpio
    	if that is all there is. Linux only
    	(default none)
  --gpiochip string
    	GPIO character device holding both lines
    	(default /dev/gpiochip0)
  --port string
    	serial device, e.g. /dev/ttyAML2
  --reset-gpio int
    	RESET in the deprecated global sysfs numbering: the fallback's
    	number, and stated alone it takes RESET off the character device
    	(default 518)
  --reset-line uint
    	RESET line offset on --gpiochip (active high: 1 resets, 0 runs)
    	(default 6)

  --version  print the identity this binary was stamped with
```

## Вход в загрузчик: `--enter`

По умолчанию `none` — **утилита не трогает никаких линий**, пока её об
этом не попросили. Это сознательно: флешер, который сам дёргает GPIO,
однажды сбросит плату, которую никто не просил сбрасывать.

| Значение | Когда |
| --- | --- |
| `none` (по умолчанию) | стик уже в загрузчике: воткнут с зажатой кнопкой BOOT |
| `gpioh1` | плата с распиновкой H1/J80; утилита сама дёрнет RESET и BOOT — через символьное устройство GPIO, а если его нет, через `/sys/class/gpio`. Только Linux |

Полярность (распиновка H1/J80): **RESET активен высоким** (1 — сброс,
0 — работа), **BOOT активен низким** (0 — вход в загрузчик).

Линии адресуются двумя способами, потому что интерфейсов ядра тоже два:

| | символьное устройство | sysfs (устаревший) |
| --- | --- | --- |
| RESET | `--gpiochip /dev/gpiochip0`, `--reset-line 6` | `--reset-gpio 518` |
| BOOT | тот же чип, `--boot-line 9` | `--boot-gpio 521` |

Утилита сначала пробует символьное устройство, а на `/sys/class/gpio`
переходит, только если его нет, либо линия уже кем-то занята (обычно —
прежним экспортом), либо узел недоступен по правам. Чем
воспользовалась каждая линия — печатается отдельной строкой: они могут
разойтись по разным интерфейсам.

Исключение — линия, для которой вы назвали **только** глобальный номер
(`--reset-gpio`/`--boot-gpio`) и ничего не сказали про символьное
устройство. Тогда символьное устройство для неё не пробуется вовсе:
адрес чипа и смещение остались бы от J80, а на вашей плате это чужие
пины. Так работает старый способ адресации, которым платы задавали до
появления `--gpiochip`.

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
    	BOOT in the deprecated global sysfs numbering, same rule
    	(default 521)
  --boot-line uint
    	BOOT line offset on --gpiochip (active low: 0 selects the ROM backdoor)
    	(default 9)
  --capture string
    	record the whole serial conversation to FILE (.session)
  --capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetHub J80'
  --enter string
    	how the part gets into its ROM bootloader before the round:
    	none   it is already there -- plug a USB stick in with BOOT held,
    	or use whatever the board provides (the default: this tool
    	touches nothing it was not told to touch)
    	gpioh1 drive RESET and BOOT yourself, the H1/J80's wiring: the
    	GPIO character device if the kernel has it, /sys/class/gpio
    	if that is all there is. Linux only
    	(default none)
  --gpiochip string
    	GPIO character device holding both lines
    	(default /dev/gpiochip0)
  --out string
    	write the dump to FILE (required)
  --port string
    	serial device, e.g. /dev/ttyAML2
  --reset-gpio int
    	RESET in the deprecated global sysfs numbering: the fallback's
    	number, and stated alone it takes RESET off the character device
    	(default 518)
  --reset-line uint
    	RESET line offset on --gpiochip (active high: 1 resets, 0 runs)
    	(default 6)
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
    	BOOT in the deprecated global sysfs numbering, same rule
    	(default 521)
  --boot-line uint
    	BOOT line offset on --gpiochip (active low: 0 selects the ROM backdoor)
    	(default 9)
  --capture string
    	record the whole serial conversation to FILE (.session)
  --capture-note value
    	extra provenance line for the capture header (repeatable), e.g. device='JetHub J80'
  --enter string
    	how the part gets into its ROM bootloader before the round:
    	none   it is already there -- plug a USB stick in with BOOT held,
    	or use whatever the board provides (the default: this tool
    	touches nothing it was not told to touch)
    	gpioh1 drive RESET and BOOT yourself, the H1/J80's wiring: the
    	GPIO character device if the kernel has it, /sys/class/gpio
    	if that is all there is. Linux only
    	(default none)
  --gpiochip string
    	GPIO character device holding both lines
    	(default /dev/gpiochip0)
  --image string
    	image to write: the full-flash flat binary (exactly 0x58000 bytes based
    	at 0x0) or Intel HEX covering the same range, e.g. the vendor's factory
    	firmware; detected by content, not extension (required)
  --port string
    	serial device, e.g. /dev/ttyAML2
  --reset-gpio int
    	RESET in the deprecated global sysfs numbering: the fallback's
    	number, and stated alone it takes RESET off the character device
    	(default 518)
  --reset-line uint
    	RESET line offset on --gpiochip (active high: 1 resets, 0 runs)
    	(default 6)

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
cc2652flasher probe --port $PORT --enter gpioh1
cc2652flasher flash --port $PORT --enter gpioh1 --image testsystem_client-cc2652p1.bin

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
