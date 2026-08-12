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

1. **Phase 1 (validated on hardware)** — Toshiba `GENERIC` IR with WH-H01EE; bidirectional `climate` (HA ↔ physical remote via `receiver_id`); CN08 compressor feedback.
2. **Phase 2 (next)** — Virtual thermostat in Home Assistant reconciled with the optocoupler `binary_sensor` (real run state vs commanded state).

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

### IR strategy and validated protocol

**Result on this unit (WH-H01EE + WP-004-03):** ESPHome `climate: toshiba` with `model: GENERIC` is the correct choice. `RAS-2819T` is not needed unless hardware behaviour changes.

Frames use the **legacy Toshiba byte protocol** (`F2 0D …`), not the 48-bit `toshiba_ac` dump format. In logs you will usually see `remote.raw` only; `dump: toshiba_ac` rarely matches and that is expected.

| Action | WH-H01EE (remote) | ESP (`climate` transmit) | Notes |
| ------ | ----------------- | ------------------------ | ----- |
| OFF | `F2 0D 03 FC 01 70 47 00 36` | identical | Full match |
| ON (Cool 24 °C, fan Low) | `F2 0D 05 FA 01 70 41 00 21 02 13` (11 bytes) | `F2 0D 03 FC 01 70 41 00 30` (9 bytes) | Same mode/temp/fan payload; remote adds `21 02` on power-on |

**Receiver → climate sync** requires all of:

- `receiver_id: ir_receiver` on the `climate` component
- KY-022 pin `inverted: true` and `pullup: true` (first `raw` value must be **positive**; if it starts with `-`, polarity is wrong)
- `tolerance: 55%` (25% fails to decode WH-H01EE timing on this bench)

**Transmit to the AC unit:** safe to use the HA climate entity once loopback and real-unit response are confirmed. OFF matches the remote exactly; for power-on, validate that the shorter ESP frame still drives the indoor unit—if not, the extra remote bytes (`21 02`) need investigation.

Fallback only if `GENERIC` stops working: try `RAS-2819T`, then manual `transmit` / raw inventory.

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



## Phase 1 — IR control and logging (current ESPHome build)

Firmware goal: **control and observe** the AC via IR and CN08 while keeping DEBUG logs for regression checks.

### What the build does

- `logger` at **DEBUG** level (`baud_rate: 0` for USB on C3).
- `remote_receiver` on GPIO3 with `inverted: true`, `pullup: true`, `tolerance: 55%`, and `dump: [toshiba_ac, raw]`.
- `climate: toshiba` (`GENERIC`) with `receiver_id: ir_receiver` — HA climate stays in sync when the WH-H01EE is used.
- `remote_transmitter` on GPIO4 (KY-005) for commands from HA.
- CN08 status `binary_sensor` (opto → GPIO5).
- Diagnostic sensors (uptime, Wi‑Fi RSSI, internal temperature).

### What it does not do yet (Phase 2)

- Does not reconcile commanded climate state with optocoupler feedback (virtual thermostat logic).
- Does not expose room temperature on the climate entity (optional later).



### Flash and view logs

```bash
cd esphome
cp secrets.yaml.example secrets.yaml   # fill in real values
esphome run main-room-ac-controller.yaml
# or logs only:
esphome logs main-room-ac-controller.yaml
```



### What to record during testing

For each action (e.g. Cool 24 °C, fan Low):

- `remote.raw` lines (decode bytes manually or compare against the table in **IR strategy**).
- Whether the HA climate entity updates when using the physical remote (confirms `receiver_id` + polarity + tolerance).
- Source: physical remote vs HA climate entity.
- AC response (yes / no) and CN08 `binary_sensor` state.

---



## Phase 2 — Virtual thermostat (roadmap)

IR and remote sync are validated; remaining work:

- Virtual thermostat in Home Assistant synchronized with the CN08 optocoupler (real compressor/run state).
- Optional: room temperature sensor for `current_temperature` on the climate entity.
- If power-on from HA fails while OFF and setpoints work: compare ESP vs WH-H01EE ON frames (`21 02` suffix on the remote).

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

1. [x] Flash firmware and open ESPHome logs (`DEBUG`).
2. [x] **KY-022 polarity:** first `raw` number is positive; if not, set `inverted: true` on the receiver pin.
3. [x] **Remote → HA sync:** WH-H01EE changes update the climate entity (`receiver_id` + `tolerance: 55%`).
4. [x] **Protocol:** `GENERIC` confirmed; OFF frames match ESP; ON remote frame is longer (see IR table).
5. [ ] **Transmit to AC:** command from HA; confirm indoor unit responds (especially power-on).
6. [ ] **CN08:** real ON/OFF → “Compressor Status” entity is consistent; adjust `inverted` on the `binary_sensor` if needed.
7. [ ] **Phase 2:** virtual thermostat using optocoupler feedback.

If `GENERIC` fails on another unit: try `RAS-2819T`, then raw/protocol inventory.

---



## License

See [LICENSE](LICENSE).