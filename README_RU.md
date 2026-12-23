# MeshCore + Ebyte E80 (LR1121) для XiaoWa / FakeTec ProMicro

В этой папке — исходники MeshCore с добавленной поддержкой LR1121 для платы
XiaoWa / FakeTec (nRF52840 ProMicro DIY, распиновка как в faketec).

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

## Сборка

Нужен PlatformIO. На этой Android-машине сборка запускается так:

```bash
cd /storage/emulated/0/Download/Lora/MeshCore
export PLATFORMIO_SYSTEM_TYPE=linux_aarch64   # Android + aarch64
pio run -e ProMicro_E80_companion_radio_ble
pio run -e ProMicro_E80_companion_radio_ble -t create_uf2
```

(Скрипт `build.sh` в корне папки делает это за вас.)

Готовый файл после сборки (цель `create_uf2`):

```
.pio/build/ProMicro_E80_companion_radio_ble/firmware.uf2
```

Уже собранные файлы лежат рядом с этой инструкцией:

- `ProMicro_E80_companion_radio_ble.uf2` — для копирования в DFU-диск `NICENANO`;
- `ProMicro_E80_companion_radio_ble.zip` — для кастомной прошивки через веб.

## Прошивка через веб (ZIP)

1. Открыть https://meshcore.io/flasher (или https://flasher.meshcore.io/) в Chrome/Edge
   на компьютере (Web Serial на Android-браузере обычно недоступен).
2. Выбрать загрузку **своей/кастомной прошивки** (Custom firmware).
3. Указать `ProMicro_E80_companion_radio_ble.zip`.
4. Перевести плату в DFU (дважды замкнуть RST и GND).
5. Разрешить браузеру доступ к последовательному порту и прошить.
6. После прошивки плата перезагрузится; подключиться по BLE как описано ниже.

ZIP имеет стандартный формат Nordic DFU (`manifest.json`, `firmware.bin`,
`firmware.dat`) и совместим с nRF52-прошивальщиком MeshCore.

## Прошивка

1. Заряженный Li-Ion аккумулятор 3.7–4.2 В подключить к B+/B− (на плате
   стоит TLV840, он сбрасывает MCU при просадке от USB).
2. Дважды замкнуть RST и GND — плата войдёт в DFU (диск `NICENANO`).
3. При переходе с Meshtastic желательно сначала прошить `erase.uf2` (у вас есть).
4. Снова войти в DFU и скопировать `ProMicro_E80_companion_radio_ble.uf2`.
5. Serial 115200: если `ERR_CHIP_NOT_FOUND (-2)` / `ERR_SPI_CMD_FAILED (-707)`
   нет — радио инициализировано.
6. В приложении MeshCore (Android, геолокация включена) подключиться по BLE.
   Если OLED не подключён — PIN `123456`. Если OLED найден, MeshCore
   генерирует случайный PIN и показывает его на экране при загрузке.

## Известные ограничения

- MeshCore не имеет официальной поддержки LR1121 для promicro-варианта;
  это ручной порт. Ветка `ProMicro_E80_*` добавлена локально.
- DIO7 не подключён → нет GNSS и WiFi-сканирования на этом модуле.
- RF-таблица проверена в Meshtastic на E80; при замене модуля (не E80) её
  нужно менять.
- Проверьте, что в `platformio.ini` RadioLib `7.8.1` содержит `LR1121`;
  в текущем дереве содержит.
