# MeshCore + Ebyte E80 (LR1121) для XiaoWa / FakeTec ProMicro

В этой папке — пропатченая прошивка MeshCore с добавленной поддержкой LR1121 для платы
XiaoWa / FakeTec (nRF52840 ProMicro DIY, распиновка как в faketec).

<img width="480" height="640" alt="306308" src="https://github.com/user-attachments/assets/3fd93034-1597-4c99-82bb-dac460626433" />


## Что сделано

В MeshCore **уже есть** драйвер `CustomLR1121` (`src/helpers/radiolib/CustomLR1121.*`),
но вариант `promicro` собирался только с SX1262. Добавлено:

1. `variants/promicro/target.h` — выбор `CustomLR1121Wrapper` при `-D USE_LR1121`.
2. `variants/promicro/target.cpp`:
   - инициализация LR1121 (`begin` с TCXO 1.8 В, CRC, explicit header);
   - таблица RF-переключателя **Ebyte E80** из Meshtastic PR #5967;
   - `setRfSwitchTable()` и `setRxBoostedGainMode(true)`;
   - сохранена ветка SX1262, так что старые прошивки не сломаны.
3. `variants/promicro/platformio.ini` — новые окружения:
   - `ProMicro_E80_companion_radio_ble` — **BLE companion (нужное)**
   - `ProMicro_E80_companion_radio_usb` — USB companion

USB и отладка
USB companion (ProMicro_E80_companion_radio_usb) использует USB CDC для бинарного протокола, поэтому отладочный вывод в этой сборке специально отключён. Для проверки радио сделана отдельная сборка ProMicro_E80_companion_radio_ble_debug: companion-протокол в ней идёт по BLE, а USB Serial на 115200 отдаёт MESH_DEBUG/MESH_PACKET_LOGGING. Вторая отладочная сборка — ProMicro_E80_companion_radio_usb_debug: USB остаётся companion-портом, а логи идут в UART1 (P0.06 TX / P0.08 RX, 115200), GPS в ней отключён. 

## Распиновка (как в fakeTec / ProMicro DIY, не «XiaoWa E80» из ТЗ)

Берётся из `variants/promicro/variant.h` и совпадает с Meshtastic
`variants/nrf52840/diy/nrf52_promicro_diy_tcxo`:

| Сигнал LR1121 | nRF52840 |
|---|---|
| SCK | P1.11 |
| MISO | P0.02 |
| MOSI | P1.15 |
| NSS / CS | P1.13 |
| IRQ (DIO9) | P0.10 |
| BUSY | P0.29 |
| RESET / NRESET | P0.09 |

TCXO: `LR11X0_DIO3_TCXO_VOLTAGE = 1.8`.

> В присланном ТЗ была таблица SCK=P0.17, MISO=P0.20, MOSI=P0.22,
> NSS=P0.24, RESET=P0.31. Это **не** распиновка fakeTec/ProMicro DIY
> (там эти пины — GPS/ADC), а сама плата прошивается тем же вариантом, что
> «faketec». Поэтому прошивка собрана под штатную распиновку fakeTec. Если
> ваша конкретная ревизия платы реально разведена на другие пины — поменяйте
> `P_LORA_*` в `variants/promicro/variant.h` и пересоберите.

## RF-переключатель E80 (ключевой момент)

Таблица из Meshtastic PR #5967 (вариант из примера кода Ebyte, а не Semtech
reference):

| Режим | DIO5 | DIO6 | DIO7 |
|---|---|---|---|
| STBY | LOW | LOW | LOW |
| RX | LOW | HIGH | LOW |
| TX (Sub-1G low power) | HIGH | HIGH | LOW |
| TX_HP (Sub-1G high power) | HIGH | LOW | LOW |
| TX_HF (2.4 GHz) | LOW | LOW | LOW |
| GNSS | LOW | LOW | HIGH |
| WiFi scan | LOW | LOW | LOW |

DIO7 на E80 не подключён, поэтому встроенные GNSS/WiFi-сканирование LR1121
не используются (внешний NMEA-GPS на этих платах можно подключить отдельно).


Уже собранные файлы лежат рядом с этой инструкцией:

## Файлы

| Файл | Назначение |
|---|---|
| `ProMicro_E80_companion_radio_usb.zip` | Обычная **USB companion** прошивка, для веб-флешера (nRF52 DFU) |
| `ProMicro_E80_companion_radio_usb.uf2` | То же, для копирования в DFU-диск `NICENANO` |
| `ProMicro_E80_companion_radio_ble.zip` | Обычная **BLE companion** прошивка, для веб-флешера |
| `ProMicro_E80_companion_radio_ble.uf2` | То же, для копирования в DFU-диск `NICENANO` |
| `ProMicro_E80_companion_radio_ble_debug.zip` | **Отладочная** прошивка: companion по BLE, логи по USB Serial |
| `ProMicro_E80_companion_radio_ble_debug.uf2` | То же, для DFU-диска |
| `ProMicro_E80_companion_radio_usb_debug.zip` | **Отладочная** USB companion: companion по USB, логи по UART1 |
| `ProMicro_E80_companion_radio_usb_debug.uf2` | То же, для DFU-диска |
| `SHA256SUMS.txt` | Контрольные суммы |

ZIP внутри содержит `manifest.json`, `firmware.bin`, `firmware.dat` — это
обычный Nordic DFU-пакет для nRF52, его принимает кастомная прошивка
MeshCore через https://meshcore.io/flasher (Chrome/Edge на компьютере).

## Обычная USB companion

Прошивка `ProMicro_E80_companion_radio_usb`:

- companion-протокол идёт через USB CDC (`Serial`);
- BLE в этой сборке не используется;
- **отладочные логи в ней выключены намеренно**: USB-порт занят бинарным
  протоколом, и вывод `MESH_DEBUG`/`MESH_PACKET_LOGGING` сломал бы его.
- В приложении MeshCore выбирайте подключение по USB (USB serial), а не BLE.

После прошивки откройте приложение, разрешите доступ к USB-порту и
подключитесь к узлу. Если порт не открывается, проверьте, что кабель
передаёт данные (не «только зарядка»), и закройте последовательные
терминалы, которые могут держать порт.

## Обычная BLE companion

`ProMicro_E80_companion_radio_ble` — штатная BLE companion-прошивка, без
отладочного вывода. Используйте её, когда нужен обычный BLE companion, а не
диагностика. Для снятия логов берите `..._ble_debug` (логи по USB Serial) или
`..._usb_debug` (логи по UART1).

PIN: если OLED не подключён — `123456`. Если OLED найден — MeshCore
генерирует случайный PIN и показывает его на экране при загрузке.

## Отладочная USB companion (логи по UART1)

`ProMicro_E80_companion_radio_usb_debug` сохраняет companion-протокол на USB
CDC, а отладочный вывод отправляет на **UART1 (Serial1)**. Это прямой вариант
«USB-прошивка + дебаг», если у вас есть USB-UART адаптер:

- USB-порт платы — для приложения MeshCore (USB companion);
- UART1: **TX = P0.06**, **RX = P0.08**, 115200 8N1, 3.3 В;
- минимально для логов: `TX (P0.06) -> RX адаптера`, `GND -> GND`;
- GPS в этой сборке отключён, потому что штатный вариант использует Serial1
  для NMEA. Не включайте одновременно GPS и этот отладочный вывод.
- в лог идут `MESH_DEBUG`, `MESH_PACKET_LOGGING` и `RADIOLIB_DEBUG_BASIC`;
- USB-порт остаётся рабочим companion-портом.

Подключение UART-адаптера — только 3.3 В (не 5 В). Если нужен только приём
логов, достаточно линии TX платы и общего GND.

## Отладочная BLE companion (логи по USB Serial)

`ProMicro_E80_companion_radio_ble_debug` сделана отдельно, потому что один
и тот же USB-порт нельзя одновременно использовать и для companion-протокола,
и для текстовых логов. В ней:

- companion-протокол — по **BLE** (как в обычной BLE-прошивке);
- **USB Serial** свободен и отдаёт отладочный вывод на **115200 8N1**;
- включены `MESH_DEBUG`, `MESH_PACKET_LOGGING` и `RADIOLIB_DEBUG_BASIC`.

Подключение приложения к этой прошивке — **по BLE**, как к обычной BLE
companion. USB Serial при этом можно смотреть в любом терминале (PuTTY,
Tera Term, minicom, `screen /dev/ttyACM0 115200`, Serial Monitor PlatformIO
и т.п.), настройки: 115200 бит/с, 8N1, без flow control.

## Прошивка через веб (ZIP)

1. Открыть https://meshcore.io/flasher (или https://flasher.meshcore.io/) в Chrome/Edge
   на компьютере (Web Serial на Android-браузере обычно недоступен).
2. Выбрать загрузку **своей/кастомной прошивки** (Custom firmware).
3. Указать `ProMicro_E80_companion_radio_ble.zip`.
4. Перевести плату в DFU.
5. Разрешить браузеру доступ к последовательному порту и прошить.
6. После прошивки плата перезагрузится; подключиться по BLE как описано ниже.

ZIP имеет стандартный формат Nordic DFU (`manifest.json`, `firmware.bin`,
`firmware.dat`) и совместим с nRF52-прошивальщиком MeshCore.

## После прошивки

В приложении MeshCore (Android, геолокация включена) подключиться по BLE.
   Если OLED не подключён — PIN `123456`. Если OLED найден, MeshCore
   генерирует случайный PIN и показывает его на экране при загрузке.

## Известные ограничения

- MeshCore не имеет официальной поддержки LR1121 для promicro-варианта;
  это ручной порт. Ветка `ProMicro_E80_*` добавлена локально.
- DIO7 не подключён → нет GNSS и WiFi-сканирования на этом модуле.
- RF-таблица проверена в Meshtastic на E80; при замене модуля (не E80) её
  нужно менять.
