# Quick-start: модуль CC2652P1 под тестом

То же, что и для EFR32, с одним отличием: у TI другой загрузчик, и
попасть в него можно только физически — нажатием BOOT или линией GPIO.

Нужен работающий [опорный сервер](quickstart-server.md) в зоне
слышимости. Сервер остаётся на EFR32 — серверной прошивки для CC2652
нет.

## 1. Скачать утилиты и прошивку

```bash
REL=https://github.com/jethome-iot/testsystem-firmware-zigbee-public/releases/latest/download
ARCH=$(uname -m); case $ARCH in x86_64) A=amd64;; aarch64) A=arm64;; esac

curl -fsSLO $REL/cc2652flasher-linux-$A
curl -fsSLO $REL/zbtest-client-linux-$A
curl -fsSLO $REL/testsystem_client-cc2652p1.bin
curl -fsSLO $REL/testsystem_client-cc2652p1.bin.sha256

sha256sum -c testsystem_client-cc2652p1.bin.sha256

chmod +x cc2652flasher-linux-$A zbtest-client-linux-$A
sudo mv cc2652flasher-linux-$A /usr/local/bin/cc2652flasher
sudo mv zbtest-client-linux-$A /usr/local/bin/zbtest-client
```

## 2. Ввести модуль в загрузчик

Утилита сама в GPIO не лезет — по умолчанию `--enter none`, то есть она
не трогает ничего, о чём её не попросили.

**USB-стик.** Вытащить, зажать кнопку BOOT, воткнуть. Пин читается
только в момент сброса, поэтому нажатие в любой другой момент ничего не
даёт, а хост вызвать этот сброс не может.

> **Одно втыкание — одна команда.** Закрытие порта возвращает чип в
> прошивку, поэтому `dump`, а следом `flash` в одном заходе не
> сработает: перед каждой командой втыкайте заново с зажатой кнопкой.

**Плата с разведёнными линиями (например JetHub J80).** Утилита введёт
модуль в загрузчик сама, если её попросить — `--enter gpio`. Номера
линий по умолчанию от J80; для другой платы задайте `--reset-gpio` и
`--boot-gpio`. Полярность: RESET активен высоким (1 — сброс), BOOT
активен низким (0 — вход в загрузчик).

## 3. Проверить связь и прошить

**J80 и другие платы с GPIO** — `--enter gpio` нужен **каждой** команде:
после закрытия порта модуль возвращается в прошивку.

```bash
PORT=/dev/ttyAML2
cc2652flasher probe --port $PORT --enter gpio     # id чипа, CRC32 от устройства
cc2652flasher flash --port $PORT --enter gpio --image testsystem_client-cc2652p1.bin
```

**USB-стик** — воткнуть с зажатой кнопкой BOOT **перед каждой**
командой, `--enter` не нужен:

```bash
PORT=/dev/ttyUSB0
# воткнуть с зажатым BOOT, затем:
cc2652flasher probe --port $PORT
# воткнуть с зажатым BOOT ещё раз, затем:
cc2652flasher flash --port $PORT --image testsystem_client-cc2652p1.bin
```

Что делает `flash` перед записью:

- сверяет **роль** в образе — серверный образ на устройство под тестом
  не попадёт;
- проверяет **CCFG**: образ, который отключил бы ROM-загрузчик, будет
  отвергнут (иначе стик прошился бы один раз и потерял восстановление);
- стирает банк, пишет только непустые участки, затем сверяет **CRC32,
  посчитанный самим устройством**.

Образ без нашего штампа (например заводская прошивка вендора) не
отвергается, но громко объявляется:

```text
notice: <файл> carries no JZFW identity stamp -- flashing a FOREIGN image; the role gate does not apply (the CCFG brick guard did)
```

## 4. Прогнать серию

```bash
zbtest-client --port $PORT --count 30
```

Формат вывода — тот же, что у EFR32-клиента
([разбор строк](quickstart-client-efr32.md#3-прогнать-серию)).

**Два числа нельзя сравнивать с EFR32:**

- **LQI.** CC2652 отдаёт сырую корреляцию `0…63`, EFR32 — шкалу RAIL
  `0…255`. Одна и та же линия читается как ~55 на одном конце и ~255 на
  другом. Сравнивайте CC2652 с историей CC2652.
- **RTT.** Метки времени у TI не откалиброваны сознательно; разность
  двух меток одной схемы годится, сравнение с другим кремнием — нет.

RSSI в dBm сравнивать можно.

---

Дальше: [встроить в скрипт](scripting.md) ·
[все ключи `cc2652flasher`](tools/cc2652flasher.md)
