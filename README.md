# Flexit-SL4R-ESPhome
Yaml for connecting Flexit SL4R to HomeAssistant by use of ESPhome
# Flexit SL4R ESPHome Integration (ESP32 + RS-485)

Control and monitor a **Flexit SL4R** heat-recovery ventilation unit (CS50 / CU50 control board) locally in **Home Assistant** using an **ESP32** and an **auto-flow RS-485 transceiver** via [ESPHome](esphome.yaml), running seamlessly in parallel with your existing **Flexit CI50** wall control panel.

> Based on the original RS-485 protocol reverse-engineering in Vongraven/Flexit-SL4R-master (https://github.com/Vongraven/Flexit-SL4R-master), which notes that the same CS50 control board is also shared with Flexit **S3R, K2R, S3RK, L4X, S4R, S6R, S7R, and L7X** models.

---

## Features

- **Home Assistant Sensors**
  - **Fan Speed Step** (`1`–`3`)
  - **Temperature Setpoint** (`15`–`25 °C`)
  - **Preheater / After-heater Active State** (`ON` / `OFF`)
  - **Supply Air Temperature (`B1` sensor)**: `0.1 °C` resolution with damped publishing to avoid bus/recorder noise (publishes immediately on `>= 0.5 °C` change, at most every `15 s` for `>= 0.1 °C` changes, plus a `60 s` heartbeat).
- **Home Assistant Controls**
  - **Fan Speed Selector** (`Trinn 1` / `Trinn 2` / `Trinn 3`), including direct jumps between step `1` and step `3`.
  - **Temperature Setpoint Slider** (`15`–`25 °C`, `1 °C` steps).
  - **Heater Toggle Switch** (`ON` / `OFF`).
  - Automatic optimistic timeout (`2.5 s`) that reverts HA controls to the unit's real state if a command is not confirmed.
- **Automatic CI50 Coexistence & Power-Cycle Recovery**
  - Passively detects at startup whether the physical CI50 panel is operating on **Panel 1 (`0x04`)** or **Panel 2 (`0x05`)** and automatically claims the free panel address (`0x05` if CI50 is on `0x04`, or `0x04` if CI50 is on `0x05`; falls back to `0x04` after `5 s` if no CI50 is observed).
  - Performs **collision-free self-announcement** in the `~29.5 ms` idle bus window immediately following `C0 01 02 20 00 E3 0A` whenever the control board is not yet actively polling the ESP32's panel address.
  - Designed for the **Flexit CS50 / CU50** bus at **19200 baud (8N1)** without modifying or disconnecting the existing wall panel.

---

## Hardware Required

- **ESP32 development board** (tested with an `ESP32-WROOM-32UE` / `esp32dev`)
- **Auto-flow RS-485-to-TTL transceiver module** (3.3 V logic compatible, hardware automatic direction control — no `DE`/`RE` GPIO pins needed)
- **DC-DC 12 V to 5 V buck converter** (steps down the Flexit bus supply to power the ESP32)
- **4-wire tap / RJ11 splice** connected in parallel with the Flexit CI50 wall panel

---

## Wiring & Connection Diagram

![Flexit SL4R ESP32 Connection Diagram](images/esphome-wiring.jpg)

### Pinout Table

| Source | Signal / Wire Color | Destination | Pin / Terminal | Notes |
| --- | --- | --- | --- | --- |
| Flexit CI50 / SL4R RJ11 bus | Yellow (`+12V`) | DC-DC Buck Converter | `+12V` input | 12 V power from Flexit bus |
| Flexit CI50 / SL4R RJ11 bus | Black (`GND`) | DC-DC Buck Converter | `GND` input | Common ground reference |
| Flexit CI50 / SL4R RJ11 bus | Green (`A+`) | RS-485 Module | `A+` screw terminal | RS-485 differential `+` |
| Flexit CI50 / SL4R RJ11 bus | Red (`B-`) | RS-485 Module | `B-` screw terminal | RS-485 differential `-` |
| DC-DC Buck Converter | Yellow (`+5V` out) | ESP32 | `5V` | Regulated 5 V supply to ESP32 |
| DC-DC Buck Converter | Black (`GND` out) | ESP32 & RS-485 Module | `GND` | Shared ground across Buck, ESP32, and RS-485 |
| RS-485 Module (TTL header) | `VCC` (brown/gold) | ESP32 | `3V3` | Powers TTL side at 3.3 V so RX/TX logic stays safe for ESP32 |
| RS-485 Module (TTL header) | `TXD` (blue) | ESP32 | `GPIO17` | UART TX configured in `esphome.yaml` |
| RS-485 Module (TTL header) | `RXD` (purple) | ESP32 | `GPIO16` | UART RX configured in `esphome.yaml` |
| RS-485 Module (TTL header) | `GND` (black) | ESP32 & Buck Converter | `GND` | Shared ground |

### Practical Wiring Notes

- **Verify polarity first:** Wire colors inside telephone/RJ11 cables vary by installation. Measure the 12 V DC pair with a multimeter before connecting the buck converter so you do not reverse `+12V` and `GND`.
- **Use 3.3 V for the RS-485 module `VCC`:** Powering the TTL side from ESP32 `3V3` keeps `RXD`/`TXD` signals at 3.3 V and avoids over-volting ESP32 GPIOs.
- **Check `TXD`/`RXD` silkscreen convention:** `esphome.yaml` configures `tx_pin: GPIO17` and `rx_pin: GPIO16`. On the pictured auto-flow RS-485 board, `TXD` connects to `GPIO17` and `RXD` connects to `GPIO16` (some third-party RS-485 breakout boards label `TX`/`RX` the opposite way, so swap those two wires if RX stays silent).
- **If no valid frames arrive:** Swap `A+` and `B-` on the RS-485 screw terminal.

---

## Installation & Configuration (`esphome.yaml`)

1. Copy [`esphome.yaml`](esphome.yaml) into your ESPHome configuration folder (for example, as `hvacvaskerom.yaml`).
2. Make sure your ESPHome `secrets.yaml` contains `wifi_ssid` and `wifi_password`.
3. **Replace secrets and identifiers before deploying:**
   - Generate your own `api.encryption.key` 
4. Flash the ESP32 over USB for the first install; subsequent updates can use **OTA** (`ota: platform: esphome`).
5. Add the discovered ESPHome device in **Home Assistant** (**Settings → Devices & Services**) using your API encryption key.

### Translating Entity Names & Options

The entity names and fan select options in [`esphome.yaml`](esphome.yaml) are written in Norwegian (`Trinn 1`, `Trinn 2`, `Trinn 3`). You can translate the `name:` fields freely. If you rename `"Trinn 1"` / `"Trinn 2"` / `"Trinn 3"`, remember to update them in **all three places** in `esphome.yaml`:

1. `select:` → `options:`
2. `select:` → `set_action:` lambda (`if (x == "...")`)
3. `interval:` → status sync block (`publish_state("...")`)

---

## Home Assistant Entities

| Entity Name (`esphome.yaml`) | ESPHome Type | English Meaning | Range / Unit / Notes |
| --- | --- | --- | --- |
| `Viftetrinn` | `sensor` | Fan speed step | `1` – `3` (integer) |
| `Settpunkt temperatur` | `sensor` | Temperature setpoint | `15` – `25 °C` (integer) |
| `Tilluftstemperatur` | `sensor` | Supply air temperature (`B1`) | `°C` (`0.1 °C` precision, damped publishing) |
| `Ettervarme aktivert` | `binary_sensor` | Preheater / after-heater active | `heat` (`ON` / `OFF`) |
| `Styr viftetrinn` | `select` | Set fan speed step | `Trinn 1`, `Trinn 2`, `Trinn 3` |
| `Styr settpunkt temperatur` | `number` | Set temperature setpoint | `15` – `25 °C` (`1 °C` slider) |
| `Styr ettervarme` | `switch` | Toggle preheater / after-heater | `ON` / `OFF` |

---

## Protocol & Technical Details

### Serial Bus Settings

- **Interface:** RS-485 differential half-duplex via auto-flow transceiver
- **UART:** `19200 baud`, `8N1`, `rx_buffer_size: 512`, `rx_timeout: 1`

### Master-Polled Bus & Panel Addressing

- The main controller (**CU50**, address `0x01`) acts as bus master and polls wall panels with 5-byte frames:
  `C3 <addr> 00 <sum1> <sum2>`
  - Panel 1 (`0x04`): `C3 04 00 C7 51`
  - Panel 2 (`0x05`): `C3 05 00 C8 53`
- On cold boot, the physical **CI50** wall panel reads its **DIP switch 3**:
  - **DIP switch 3 = OFF** → CI50 uses **Panel 1 (`0x04`)** (`C0 04 02 22 00 E8 1A` idle / `C1 04 0A 22 00 "R1A 2.3 " 88 A4` version).
  - **DIP switch 3 = ON** → CI50 uses **Panel 2 (`0x05`)** (`C0 05 02 22 00 E9 1E` idle / `C1 05 0A 22 04 "R1A 2.3 " 8D D4` version).
- **Auto-detection & self-announcement:**
  - Because hardcoding a panel address would collide if the CI50 changes address (for example after a power outage), the ESP32 listens passively on startup for valid `C0 <addr> 02 22 00` or `C1 <addr> 0A 22` frames (`0x04` or `0x05`) and picks the opposite address (defaulting to `0x04` after `5 s` if no CI50 is seen).
  - If the chosen panel address is not currently polled by CU50, the ESP32 announces itself during the `~29.5 ms` silent gap right after `C0 01 02 20 00 E3 0A` (cycling between version, idle, and neutral status frames).
  - Once polled, ESP32 replies `~2 ms` after each `C3 <esp_addr> 00 <s1> <s2>` with an idle frame (`C0`), a version frame (`C1 <addr> 0A 22 <ver_b4> "R1A 2.3 " <s1> <s2>`, every 8th poll, where `ver_b4` is `0x00` for `0x04` and `0x04` for `0x05`), or a 13-byte command frame when changes are queued.

### Frame Formats & Checksum

- **Checksum (Fletcher-16 variant)** over all preceding bytes in the frame:
  - `sum1 = (sum1 + byte[i]) % 256`
  - `sum2 = (sum2 + sum1) % 256`
- **Command Frame (13 bytes, sent in response to poll):**
  `C1 <addr> 08 20 0F 00 <fan_byte> <heat_byte> 04 00 <temp_byte> <sum1> <sum2>`
  - `<fan_byte>`: `(current_step << 4) | target_step` (e.g., `0x12` transitions step `1 → 2`, `0x13` jumps `1 → 3`, `0x31` jumps `3 → 1`).
  - `<heat_byte>`: `0` = OFF, `128` (`0x80`) = ON.
  - `<temp_byte>`: Target temperature directly in `°C` (`15`–`25`).
- **Status Frame (32 bytes from CU50):**
  Starts with `C3 01 00 C4 4B C1 01 16` followed by 24 payload bytes (`raw[0..23]`):
  - `raw[5]`: Fan step (`17` / `0x11` = step 1, `34` / `0x22` = step 2, `51` / `0x33` = step 3)
  - `raw[6]`: Heater setting (`0` = OFF, `128` = ON)
  - `raw[9]`: Temperature setpoint (`15`–`25 °C`)
- **Temperature Measurement Frame (35 bytes from CU50):**
  Header `C2 01 1E 20 00` contains IEEE-754 `float` values; **register 1** (4 bytes at frame offset `+9..+12`) reports the **supply air temperature (`B1`)** in `°C`. Unconnected NTC sensor inputs report `-55.0 °C`.

---

## Troubleshooting

Connect to **ESPHome Logs** (wireless or USB) to inspect bus activity:

- **Expected normal startup logs:**
  - `Detekterte fysisk CI50 på 0x04 -> ESP32 bruker 0x05` (or vice versa)
  - `Panel 0x05 poll aktiv på bussen`
  - `Status: Vifte=1 | Settpunkt=23°C | Ettervarme=AV`
- **When changing a control in Home Assistant:**
  - `FLEXIT_TX`: `Sendt via 0x05: fan=0x12 (1->2), ettervarme=0, temp=23°C ...` followed shortly by an updated `FLEXIT: Status: ...` line.
- **No `Status:` logs at all:**
  - Verify UART baud rate is `19200` (not `9600`).
  - Swap `A+` and `B-` on the RS-485 bus terminals, or check `TXD`/`RXD` wiring to `GPIO17`/`GPIO16`.
- **Status updates work, but commands are ignored for a short while after reboot/power loss:**
  - Wait up to `60–90 s` after cold boot for CU50 to scan/re-register the panel address alongside automatic `C0 01` self-announcement.
  - Confirm `Detekterte fysisk CI50` and `Panel 0xXX poll aktiv på bussen` appear in the logs (ensures ESP32 and CI50 are not sharing the same address).

---

## Credits & Disclaimer

- Protocol framing, register offsets, and checksum documentation originate from the [`Flexit-SL4R-master`](README.md) Arduino project.
- **Disclaimer:** This is an unofficial DIY integration. Modifying low-voltage HVAC control wiring and running custom firmware is done at your own risk. Always double-check 12 V DC polarity and isolate power before making wiring changes.
