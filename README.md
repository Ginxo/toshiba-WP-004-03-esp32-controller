# Toshiba WP-004-03 ESP32 Controller

Smart controller for a Toshiba air conditioner using an **ESP32-C3 Supermini** + **ESPHome** (ESP-IDF), housed in a compact enclosure (90×65×36 mm).

The system sends infrared (IR) commands and reads the real compressor on/off state in isolation through the indoor unit PCB diagnostic port **CN08**.

---

## Project overview


| Item         | Detail                                                                                |
| ------------ | ------------------------------------------------------------------------------------- |
| Goal         | Smart-home control of the Toshiba AC via Home Assistant (IR commands + real feedback) |
| MCU          | ESP32-C3 Supermini, 4 MB flash                                                        |
| Framework    | ESPHome / ESP-IDF                                                                     |
| Enclosure    | 90 × 65 × 36 mm                                                                       |
| Power supply | HLK-5M05 (220 V → 5 V, 90° bent pins)                                                 |




### Roadmap

1. **Phase 1 (current)** — IR frame capture and logging; test `climate: toshiba` to transmit and compare against the physical remote.
2. **Phase 2** — Final virtual thermostat in Home Assistant, synchronized with the optocoupler `binary_sensor`.

---



## Investigation phase and technical findings



### Identified Toshiba equipment

| Part            | Identification                          |
| --------------- | --------------------------------------- |
| Remote control  | **WH-H01EE** (reference for IR mapping) |
| Indoor PCB      | **WP-004-03** / **WP-004-05** series    |
| Diagnostic port | **CN08** (4 pins)                       |

#### Remote control (WH-H01EE)

![Toshiba WH-H01EE air conditioner remote control](docs/images/wh-h01ee-remote.webp)

Physical remote used for IR frame capture and comparison against ESP-transmitted commands.

#### Indoor PCB (WP-004-03)

![Toshiba WP-004-03 indoor unit PCB — component side with CN08 connector](docs/images/wp-004-03-pcb.webp)

**WP-004-03** component side. **CN08** is the white 4-pin connector on the right edge (between CN13 and CN15), used for isolated compressor status readout via the optocoupler.

CN08 appears in Toshiba service manuals as a PCB connector; there is no unified public pinout across all models. This repository documents **measured behavior on this specific unit**.

### CN08 — initial hypothesis vs reality

**Initial hypothesis (rejected):**

- Pin 1 (fixed 5 V) → optocoupler anode  
- Pin 2 (GND) → optocoupler cathode

That wiring would leave the opto **always active**, because pin 1 to pin 2 reads ~5 V both when the AC is off and on.

### CN08 measurements

**When off:**


| Measurement                | Result |
| -------------------------- | ------ |
| Pin 4 vs all other pins    | ~0 V   |
| Pin 1–2                    | ~5 V   |
| Pin 1 vs others (except 2) | ~0 V   |
| Pin 2–3                    | ~5 V   |


**When on:**


| Measurement     | Result |
| --------------- | ------ |
| Pin 4–1 and 4–3 | ~5 V   |
| Pin 4–2         | ~0 V   |
| Pin 1–2         | ~5 V   |
| Pin 2–3         | ~5 V   |




### Conclusion

- The useful signal is on **pin 4** (toggles between OFF ≈ 0 V and ON ≈ 5 V vs pin 1 / pin 3).
- Pins 1–2 and 2–3 stay at ~5 V in both states → not suitable as status inputs.

**Corrected optocoupler wiring:**


| Opto          | Connection                          |
| ------------- | ----------------------------------- |
| Anode (`+`)   | **CN08 pin 4**                      |
| Cathode (`-`) | **CN08 pin 1** (alternative: pin 3) |
| `OUT`         | ESP32 **GPIO5** (`pullup: true`)    |


If the Home Assistant entity logic appears inverted, add `inverted: true` to the `binary_sensor`.

### IR strategy

1. Try the native ESPHome `climate: toshiba` platform with `model: GENERIC` first.
2. If the unit does not respond or frames do not match the remote → try `RAS-2819T`.
3. Only if both fail → manual code inventory (`transmit_toshiba_ac` / `raw`).

Preferred validation: transmit from the ESP, capture with the KY-022, and compare the same action against the WH-H01EE remote.

---



## Electronic components


| Component                     | Role                           |
| ----------------------------- | ------------------------------ |
| ESP32-C3 Supermini            | MCU + Wi‑Fi                    |
| HLK-5M05                      | AC‑DC power supply 220 V → 5 V |
| KY-022                        | IR receiver                    |
| KY-005                        | IR transmitter                 |
| 1-channel optocoupler (3–5 V) | Isolation of CN08 signal       |




### Power buses


| Bus   | Source           | Destination                        |
| ----- | ---------------- | ---------------------------------- |
| 5 V   | HLK-5M05 output  | ESP32 `5V` pin and KY-005 `VCC`    |
| 3.3 V | ESP32 `3.3V` pin | KY-022 `VCC` and optocoupler `VCC` |
| GND   | Common ground    | HLK, ESP32, KY-022, KY-005, opto   |


---



## Wiring diagram



### GPIO pins


| Signal                 | ESP32-C3 pin | Component         |
| ---------------------- | ------------ | ----------------- |
| IR receiver (data)     | **GPIO3**    | KY-022 `S`        |
| IR transmitter (data)  | **GPIO4**    | KY-005 `S`        |
| CN08 status (opto OUT) | **GPIO5**    | Optocoupler `OUT` |




### Diagram

Power and signal wiring (simplified):

```mermaid
flowchart LR
  HLK[HLK-5M05 5V] --> Esp5V[ESP32 5V]
  HLK --> Ky005Vcc[KY-005 VCC]
  Esp3V[ESP32 3.3V] --> Ky022Vcc[KY-022 VCC]
  Esp3V --> OptoVcc[Opto VCC]
  Gnd[Common GND] --> EspGnd[ESP32 GND]
  Gnd --> Ky022Gnd[KY-022 GND]
  Gnd --> Ky005Gnd[KY-005 GND]
  Gnd --> OptoGnd[Opto GND]

  Cn08Pin4[CN08 pin 4] --> OptoAnode[Opto anode]
  Cn08Pin1[CN08 pin 1] --> OptoCathode[Opto cathode]
  OptoOut[Opto OUT] --> Gpio5[GPIO5]

  Gpio4[GPIO4] --> Ky005Data[KY-005 data]
  Ky005Data -->|IR transmit| AcIr[AC IR window]
  Remote[WH-H01EE] -->|IR transmit| AcIr
  AcIr -->|IR receive| Ky022Data[KY-022 data]
  Ky022Data --> Gpio3[GPIO3]
```

ASCII reference (if the diagram above does not render):

```
HLK-5M05 5V ──► ESP32 5V, KY-005 VCC
ESP32 3.3V ──► KY-022 VCC, Opto VCC
Common GND ──► ESP32, KY-022, KY-005, Opto

CN08 pin 4 ──► Opto anode (+)
CN08 pin 1 ──► Opto cathode (-)
Opto OUT ──► GPIO5

GPIO4 ──► KY-005 ──► IR ──► AC unit
WH-H01EE remote ──► IR ──► AC unit ──► IR spill ──► KY-022 ──► GPIO3
```



---



## Phase 1 — Capture and logging (first ESPHome build)

The **v1 firmware** has an explicit goal: **log everything the KY-022 receives** for interpretation **after** bench testing.

### What v1 does

- `logger` at **DEBUG** level (`baud_rate: 0` for USB on C3).
- `remote_receiver` with `dump: [toshiba_ac, raw]` — each remote button press or transmitter loopback produces log lines.
- `climate: toshiba` (`GENERIC` by default) to **transmit** test commands and compare ESP frames vs WH-H01EE.
- CN08 status `binary_sensor` (opto → GPIO5).
- Diagnostic sensors (uptime, Wi‑Fi RSSI, internal temperature).



### What v1 does not do

- Does not interpret or catalog IR codes as a final product.
- Does not finalize the virtual thermostat (Phase 2).
- Does not assume `GENERIC` is the correct protocol until validated on hardware.



### Flash and view logs

```bash
cd esphome
cp secrets.yaml.example secrets.yaml   # fill in real values
esphome run main-room-ac-controller.yaml
# or logs only:
esphome logs main-room-ac-controller.yaml
```



### What to record during testing

For each action (e.g. Cool 24 °C, fan Auto):

- `Received Toshiba AC: ...` lines (`rc_code_1`, `rc_code_2` if present).
- `raw` dump if `toshiba_ac` does not decode.
- Source: physical remote vs HA climate entity.
- AC response (yes / no) and CN08 `binary_sensor` state.

---



## Phase 2 — Control (roadmap)

After Phase 1 validation:

- Tune `toshiba_model` (`GENERIC` / `RAS-2819T`) or fall back to inventoried codes.
- Virtual thermostat in Home Assistant synchronized with real optocoupler state.
- Optional: room temperature sensor for `current_temperature` on the climate entity.

---



## Repository structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── images/
│       ├── wp-004-03-pcb.webp
│       └── wh-h01ee-remote.webp
└── esphome/
    ├── main-room-ac-controller.yaml
    ├── secrets.yaml.example
    └── secrets.yaml              # local, do not commit
```



### ESPHome conventions

The YAML follows the same pattern as other home nodes:

1. `substitutions` **first** — device name, pins, `toshiba_model`, network nested under `network:`.
2. **Credentials via** `!secret` — never hardcoded in the committed YAML.
3. References `${name}`, `${pin_remote_receiver}`, `${network.static_ip}`, `${toshiba_model}`, etc.


| `secrets.yaml` key   | Usage              |
| -------------------- | ------------------ |
| `wifi_ssid`          | Wi‑Fi              |
| `wifi_password`      | Wi‑Fi              |
| `api_encryption_key` | Home Assistant API |
| `ota_password`       | OTA                |
| `ap_password`        | Fallback hotspot   |


To change the Toshiba model during testing, edit only:

```yaml
substitutions:
  toshiba_model: RAS-2819T   # or GENERIC
```

---



## Test procedure (checklist)

When hardware is assembled:

1. [ ] Flash v1 and open ESPHome logs (`DEBUG`).
2. [ ] **IR loopback (optional):** point KY-005 ↔ KY-022; change climate mode/temp from HA; verify `Received Toshiba AC` and/or `raw` in logs.
3. [ ] **Remote comparison:** same action from HA and WH-H01EE; record codes.
4. [ ] **IR success criteria:** frames match **or** the AC responds to ESP commands (note protocol differences if any).
5. [ ] **CN08:** real ON/OFF → “Compressor Status” entity is consistent; adjust `inverted` if needed.
6. [ ] If `GENERIC` does not drive the unit: switch to `RAS-2819T` and repeat steps 3–4.
7. [ ] Only if both fail → Phase B (`transmit_toshiba_ac` / raw inventory).

---



## License

See [LICENSE](LICENSE).