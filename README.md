# Meshcore-ebyte-e80-Lr1121-xiaowa-faketec-promicro
MeshCore + Ebyte E80 (LR1121) для XiaoWa / FakeTec ProMicro firmware
nrf52840 base.

Пропатченая прошивка meshcore для lr1121 на базе исходников meshtastic.

Прошивка через веб (ZIP)
Открыть https://meshcore.io/flasher (или https://flasher.meshcore.io/) в Chrome/Edge на компьютере (Web Serial на Android-браузере обычно недоступен).
Выбрать загрузку своей/кастомной прошивки (Custom firmware).
Указать ProMicro_E80_companion_radio_ble.zip.
Перевести плату в DFU.
Разрешить браузеру доступ к последовательному порту и прошить.
После прошивки плата перезагрузится; подключиться по BLE как описано ниже.
ZIP имеет стандартный формат Nordic DFU (manifest.json, firmware.bin, firmware.dat) и совместим с nRF52-прошивальщиком MeshCore.
<img width="480" height="640" alt="306308" src="https://github.com/user-attachments/assets/20a6df63-a74d-4c48-82d4-40c79ce81efa" />
