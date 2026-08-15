# Quick-start: опорный сервер

Сервер — стик EFR32MG21, который отвечает на запросы клиентов. Хост ему
не нужен: воткнут в питание — работает. Один сервер обслуживает все
стенды в зоне слышимости.

Всё ниже — на чистом Linux, `amd64` или `arm64`.

## 1. Скачать утилиту и прошивку

```bash
REL=https://github.com/jethome-iot/testsystem-firmware-zigbee-public/releases/latest/download
ARCH=$(uname -m); case $ARCH in x86_64) A=amd64;; aarch64) A=arm64;; esac

curl -fsSLO $REL/efr32flasher-linux-$A
curl -fsSLO $REL/zbtest-server-linux-$A
curl -fsSLO $REL/testsystem_server-efr32mg21.gbl
curl -fsSLO $REL/testsystem_server-efr32mg21.gbl.sha256
curl -fsSLO $REL/SHA256SUMS

sha256sum -c testsystem_server-efr32mg21.gbl.sha256

# без проверки на пустоту grep вернёт ничего, а sha256sum на пустом
# вводе — успех, и «проверка» пройдёт молча
sums=$(grep -E "(efr32flasher|zbtest-server)-linux-$A\$" SHA256SUMS)
[ "$(printf '%s\n' "$sums" | grep -c .)" = 2 ] || { echo "в SHA256SUMS нет строк для $A"; exit 1; }
printf '%s\n' "$sums" | sha256sum -c -

chmod +x efr32flasher-linux-$A zbtest-server-linux-$A
sudo mv efr32flasher-linux-$A /usr/local/bin/efr32flasher
sudo mv zbtest-server-linux-$A /usr/local/bin/zbtest-server
```

## 2. Найти порт

```bash
ls -l /dev/serial/by-id/          # стабильные имена, не зависят от порядка втыкания
```

Если доступа к порту нет: `sudo usermod -aG dialout $USER`, затем
перелогиниться.

## 3. Прошить

```bash
PORT=/dev/ttyUSB0

efr32flasher probe  --port $PORT           # что это: приложение или загрузчик
efr32flasher launch --port $PORT           # если ответило EZSP — увести в загрузчик
efr32flasher flash  --port $PORT --file testsystem_server-efr32mg21.gbl
```

Ожидаемый ответ последней команды — одна строка о том, что запись
прошла и образ поднялся:

```text
firmware upload complete: new image answered EZSP
```

Версию утилита не спрашивает: добавьте `--expect-ezsp`, если нужно,
чтобы она спросила её и напечатала. Если стик уже в загрузчике, шаг
`launch` пропускается.

**Если стик не отвечает вообще.** У JetStick Z4 нет линии сброса:
вытащить, зажать кнопку на плате, воткнуть — стик стартует в
загрузчике, дальше `flash` без `launch`.

## 4. Проверить, что сервер живой

```bash
zbtest-server --port $PORT
```

Печатает, кого слышит:

```text
server node-0c30 (0x0c30) ch=25 fw=0.2.0+337 — listening, ^C to stop
10:36:01.827  DISCOVER       node-51ee  seq=1    rssi=-58 lqi=255  reply=sent+acked
10:36:04.315  stats  decoded=1 queued=1 sent=1 failed=0 ack=1/1 captured=1 missed=0
```

(строки взяты со стенда; у вас будут свои адреса и своя версия)

Первая строка — это сам сервер: его короткий адрес, канал и версия
прошивки. Дальше идут кадры, которые он принял и на которые ответил.

Утилита нужна только для наблюдения. **Убедились — можно закрывать:**
сервер продолжит отвечать сам.

## 5. Оставить работать

Сервер не требует ни хоста, ни автозапуска, ни сервиса — только
питание. Достаточно воткнуть его в любой USB-порт с питанием в зоне
слышимости стендов.

---

Дальше: [клиент на EFR32](quickstart-client-efr32.md) ·
[клиент на CC2652](quickstart-client-cc2652.md)
