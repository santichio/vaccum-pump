# vaccum-pump — Project Notes

> Repurpose 2× salvaged pumps from the Creality Filament Vacuum Storage Kit into a mains-powered, Wi-Fi-connected vacuum station driven by a Raspberry Pi Pico WH.

| Field | Value |
|---|---|
| Repo | `vaccum-pump` (GitHub, not created yet) |
| Last update | 2026-12-13 |
| Phase | 0 — Component check & pump bench test |
| Case / base | 3D printed by owner (out of scope here) |

---

## 1. Goals

- Reuse **only the pumps** (2 units) from the original kit.
- Power from the wall: **100–240 VAC** (110 V / 220 V).
- Adjustable **power** (vacuum strength) and **time** (run duration).
- Press **Start** → pump runs until the timer ends → stops automatically.
- Show a **big countdown timer** on the display.
- Report status/timer to a **server** over Wi-Fi.
- Status LEDs:

| LED | State | Meaning |
|---|---|---|
| Red | Solid | Not ready |
| Red | Blinking | Error (error code on display) |
| Green | Blinking | Ready to vacuum |
| Green | Solid | Vacuuming |
| Green | Off | Not ready |

---

## 2. Salvaged hardware — findings

| Item | Finding | Decision |
|---|---|---|
| Original kit | [Creality Filament Vacuum Storage Kit](https://store.creality.com/products/filament-vacuum-storage-kit) — store page lists **no pump specs** | Specs must come from bench test |
| Pump | Mini diaphragm air pump, brushed DC motor ~24 mm Ø ("370" class), 2 nozzles (inlet/outlet), no markings. Typical for class: 0.3–0.6 A running, ~1–1.5 A stalled at 3.7 V (**unverified**) | ✅ Reuse (×2) |
| Battery | IMR 14500, 3.7 V, 400 mAh, 1.48 Wh, LI-WORLD, date code 2025-09-18 | 🗑️ Discard / recycle. Likely failure cause (deep discharge). If < 2.5 V, do **not** recharge |
| PCB | `JLB-K01` (中山洁丽宝 / Zhongshan Jielibao): USB-C charge input, 6-pin charger/logic IC, D1 power device, toggle push button, 2-pin battery connector; motor soldered directly to PCB | 🗑️ Discard after Test A |

---

## 3. Design decisions

| Topic | Decision | Trade-off |
|---|---|---|
| Mains input | **Closed external charger 100–240 VAC → 5 V / 3 A**, into a **USB-C sink breakout** (5.1 kΩ on CC1/CC2) | No mains wiring inside a printed plastic case (PLA softens ~60 °C). Any phone charger works. One extra cable |
| Pump drive | 5 V rail, **low-side logic-level MOSFET**, **PWM @ 20 kHz** = power control | Simple, silent. Motor is a 1S Li-ion part (≤ 4.2 V) → firmware **caps duty at 80 %** (~4 V avg) until bench test approves 5 V |
| 2 pumps | 2 independent channels (2 MOSFETs, 2 PWM pins) | +~US$1; UI can run P1, P2 or both (pending confirmation) |
| End condition | Stop when timer expires | Phase 2: pressure sensor to stop at target vacuum and detect leaks |
| Firmware | **MicroPython** | Fast iteration; C SDK not needed |
| Server | Wi-Fi, **HTTP POST JSON** (assumed) | Pending: own endpoint vs Home Assistant vs MQTT |
| Input knob | **EC11 rotary encoder with switch** (to buy) | The blue 10-turn pot on hand is poor for menus (absolute, no click) |

---

## 4. Block diagram

```mermaid
flowchart LR
    AC[100-240 VAC] --> ADP[5V 3A charger]
    ADP --> USBC[USB-C sink<br/>5.1k CC1/CC2]
    USBC --> SW[MTS-102 power switch]
    SW --> F[Polyfuse 2.5A] --> V5[5V rail<br/>470uF + 100nF]
    V5 --> D1[SS14] --> PICO[Pico WH VSYS]
    V5 --> M1[Pump 1 + SS14 + 100nF] --> Q1[AO3400A Q1] --> GND((GND))
    V5 --> M2[Pump 2 + SS14 + 100nF] --> Q2[AO3400A Q2] --> GND
    PICO -- GP20 PWM --> Q1
    PICO -- GP21 PWM --> Q2
    PICO -- I2C GP4/GP5 --> OLED[SSD1306 0.96in]
    ENC[EC11 encoder] --> PICO
    BTN[Start / Back] --> PICO
    PICO --> LEDR[Red LED]
    PICO --> LEDG[Green LED]
    PICO -. Wi-Fi HTTP POST .-> SRV[Server]
```

### Pump channel (×2)

```mermaid
flowchart TB
    V5[+5V] --> MP[Motor +]
    MP --- MOT((Pump motor)) --- MN[Motor -]
    DF[SS14 flyback<br/>cathode to +5V, anode to Motor -] -.across.- MOT
    CS[100nF ceramic] -.across.- MOT
    MN --> D[MOSFET Drain]
    S[MOSFET Source] --> GND((GND))
    GPIO[Pico GP20 / GP21] --> RG[100R gate resistor] --> G[MOSFET Gate]
    G --> RPD[10k pull-down] --> GND
```

---

## 5. Component sizing

| Part | Value | Rationale |
|---|---|---|
| MOSFET Q1/Q2 | **AO3400A** (SOT-23) or **IRLZ44N** (TO-220, easier to hand-solder) | Fully on at 3.3 V gate. AO3400A: 5.7 A, ~30 mΩ — large margin |
| Gate resistor | 100 Ω | Limits GPIO current spike, damps ringing |
| Gate pull-down | 10 kΩ gate → GND | Pump stays off during boot/reset |
| Flyback diode (per motor) | **SS14 / 1N5819**, cathode → +5 V | Clamps inductive kick; Schottky is fast enough for 20 kHz |
| Motor snubber | 100 nF ceramic across motor terminals | Reduces brush noise (OLED / Wi-Fi glitches) |
| Bulk capacitor | 470 µF / 16 V electrolytic + 100 nF on 5 V rail | Absorbs motor inrush |
| VSYS diode | SS14, 5 V rail → VSYS | Pico datasheet method: USB + external 5 V can coexist |
| Fuse | 2.5 A polyfuse after switch | Short / dual-stall protection — **re-size after bench test** |
| Red LED resistor | **150 Ω** → (3.3 − 2.0) / 150 ≈ 9 mA | Within GPIO limit (12 mA max) |
| Green LED resistor | **150 Ω** if Vf ≈ 2.1 V; **47 Ω** if bright InGaN (Vf ≈ 3.0 V) | Measure Vf with multimeter diode mode |
| Buttons | To GND, internal pull-ups, optional 100 nF to GND | Debounce in firmware |
| EC11 | A/B/SW to GND, internal pull-ups; optional 10 kΩ ext. pull-ups + 10 nF on A/B | Cleaner counting. Power from **3V3**, never 5 V |
| MTS-102 | Rated 3 A @ 250 VAC → OK for 5 V DC 3 A | Switches DC side only; use center + one outer pin |
| Charger | 5 V **3 A** | 2 pumps × ≤ 1 A + Pico/OLED ~0.15 A + margin — confirm with bench test |

**Power budget (estimate, to confirm)**

| Load | Current |
|---|---|
| Pump 1 (running) | ≤ 0.6 A |
| Pump 2 (running) | ≤ 0.6 A |
| Pico WH (Wi-Fi active) | ~0.1 A |
| OLED + LEDs | ~0.05 A |
| **Total running** | **~1.4 A** |
| Worst case (both stalled) | ~3 A → fuse/charger sized accordingly |

---

## 6. Pin map — Pico WH

Full board specs and the official pinout photo: [raspberry-pi-pico-wh.md](./raspberry-pi-pico-wh.md).

| GPIO | Pico pin | Function |
|---|---|---|
| GP4 | 6 | I2C0 SDA (OLED) |
| GP5 | 7 | I2C0 SCL (OLED) |
| GP10 | 14 | Encoder A |
| GP11 | 15 | Encoder B |
| GP12 | 16 | Encoder SW |
| GP13 | 17 | Button Start / Confirm |
| GP14 | 19 | Button Back / Cancel |
| GP15 | 20 | Red LED |
| GP16 | 21 | Green LED |
| GP20 | 26 | Pump 1 PWM (slice 2A) |
| GP21 | 27 | Pump 2 PWM (slice 2B) |
| GP26 / ADC0 | 31 | Reserved — pressure sensor (Phase 2) |
| GP27 / ADC1 | 32 | Optional — 10-turn pot as power knob |
| 3V3(OUT) | 36 | OLED VDD, encoder, pot |
| VSYS | 39 | 5 V rail via SS14 |
| GND | 3, 8, 13, 18, 23, 28, 38 | Ground (AGND = 33 for pot) |

> GP23/24/25/29 are used internally by the Pico W wireless chip — do not use.

---

## 7. BOM & status

Legend: ✅ have · ⚠️ have, issue · ❌ need · 🔜 phase 2 · 🗑️ discard

| # | Item | Qty | Status | Notes |
|---|---|---|---|---|
| 1 | Raspberry Pi Pico WH | 1 | ✅ | Confirmed (FCC ID Pico W, headers soldered) |
| 2 | Toggle switch MTS-102 (SPDT ON-ON) | 1 | ✅ | Power on/off |
| 3 | OLED 0.96" 128×64 SSD1306 I2C (`GM009605v4.3`) | 1 | ✅ | Pin order **GND, VDD, SCK, SDA**; addr 0x3C. Specs: [ssd1306-oled.md](./ssd1306-oled.md) |
| 4 | Tactile push button 12×12 mm | 2 | ⚠️ | Only **1** seen in photo |
| 5 | LED 5 mm red | 1 | ✅ | |
| 6 | LED 5 mm green | 1 | ✅ | Measure Vf |
| 7 | Rotary encoder EC11 with switch | 1 | ❌ | Part on hand is a **10-turn pot (3590S-style)**, not EC11 |
| 8 | 10-turn potentiometer (on hand) | 1 | ⚠️ | Optional power knob on GP27 |
| 9 | Pump (salvaged) | 2 | ⚠️ | Untested — see §8 |
| 10 | 5 V / 3 A charger, 100–240 VAC, closed | 1 | ❌ | Any USB-C phone charger with 5 V 3 A |
| 11 | USB-C sink breakout (5.1 kΩ CC1/CC2) | 1 | ❌ | |
| 12 | MOSFET AO3400A (or IRLZ44N) | 2 | ❌ | |
| 13 | Schottky SS14 / 1N5819 | 3 | ❌ | 2 flyback + 1 VSYS |
| 14 | Electrolytic 470 µF / 16 V | 1 | ❌ | |
| 15 | Ceramic 100 nF | 4 | ❌ | 2 motor snubbers + rail + spare |
| 16 | Resistor 100 Ω | 2 | ❌ | Gates |
| 17 | Resistor 10 kΩ | 2 | ❌ | Gate pull-downs (+ optional encoder pull-ups) |
| 18 | Resistor 150 Ω | 2 | ❌ | LEDs |
| 19 | Resistor 47 Ω | 1 | ❌ | Only if green is InGaN |
| 20 | Polyfuse 2.5 A | 1 | ❌ | Re-size after bench test |
| 21 | Perfboard, JST-PH 2-pin ×2, 22 AWG wire | — | ❌ | Pumps pluggable |
| 22 | Silicone tube + T / check valve | — | ❓ | Reuse from kit if compatible |
| 23 | Breadboard 830 points | 1 | ✅ | Prototyping |
| 24 | Pressure sensor XGZP6847A (−100…0 kPa) | 1 | 🔜 | Stop at target vacuum, leak detection |
| 25 | Current sensor INA219 | 1 | 🔜 | Stall / error detection |
| — | Original PCB `JLB-K01` + IMR 14500 battery | — | 🗑️ | Recycle battery properly |

---

## 8. Pump bench test (power bench)

### Test A — original board diagnosis (~5 min)

1. Unplug the battery connector and measure the cell: **≥ 3.0 V** probably OK, **< 2.5 V** dead (likely root cause).
2. Set the bench supply to **3.7 V, current limit 1.0 A**; connect to the board's battery connector respecting red/black polarity.
3. Press the button. If the pump runs, the motor and board are OK and the battery was the fault. Continue to Test B anyway (sizing data needed).

### Test B — motor alone (repeat for both pumps)

1. Desolder the two motor solder blobs; mark **+** (side the red wire led to).
2. Multimeter Ω across motor, 3 readings while turning the shaft slightly. **~2–10 Ω OK**; open = dead brush; ~0 Ω = short.
3. Identify the **inlet** nozzle (finger test: the one that sucks).
4. Bench at **1.0 V, limit 0.5 A**; raise slowly until the motor starts → **V_start** (sets minimum PWM duty).
5. Sweep the voltages in the table, ~10 s each. At **5.0 V** run 60 s and check temperature (must stay touchable, < 60 °C).
6. **Stall test:** raise limit to **2 A**, block the inlet for **≤ 2 s**, read current (this is the real load with a sealed bag; sizes fuse and charger).

### Results

| Measurement | Pump 1 | Pump 2 |
|---|---|---|
| Battery voltage (V) | | — |
| Test A: pump runs on 3.7 V via board? (Y/N) | | |
| Motor resistance (Ω) | | |
| Inlet nozzle identified (Y/N) | | |
| V_start (V) | | |
| I @ 3.0 V (A) | | |
| I @ 3.7 V (A) | | |
| I @ 4.2 V (A) | | |
| I @ 5.0 V (A) | | |
| Suction feel 3.7 V vs 5.0 V | | |
| Blocked-inlet I @ 3.7 V (A) | | |
| Blocked-inlet I @ 5.0 V (A) | | |
| Temperature after 60 s @ 5.0 V | | |

**Pass criteria**

| Criterion | Result |
|---|---|
| Runs smoothly at 3.7 V with stable current | Pump usable |
| 60 s @ 5.0 V touchable **and** blocked I ≤ 1.5 A | 100 % PWM duty allowed |
| Otherwise | Keep firmware cap at 80 % duty |

---

## 9. Breadboard check (no pump) — `hw_check.py`

### Wiring

| Part | Part pin | Pico pin (GPIO) |
|---|---|---|
| OLED | GND / VDD / SCK / SDA | 38 (GND) / 36 (3V3) / 7 (GP5) / 6 (GP4) |
| Button Start | leg A → GPIO, leg B → GND | 17 (GP13) |
| Button Back | leg A → GPIO, leg B → GND | 19 (GP14) |
| EC11 | A / B / SW (commons → GND) | 14 (GP10) / 15 (GP11) / 16 (GP12) |
| Red LED | anode → 150 Ω → GPIO, cathode → GND | 20 (GP15) |
| Green LED | anode → 150 Ω → GPIO, cathode → GND | 21 (GP16) |
| Pot (optional) | ends → 3V3 and AGND (33), wiper → | 32 (GP27) |

> Never connect an LED without its series resistor. Set `USE_LEDS = False` until resistors are available (or use 220–330 Ω).

### Run

1. Flash MicroPython for **Pico W** (hold BOOTSEL, plug USB, copy the `.uf2`).
2. `mpremote mip install ssd1306`
3. `mpremote run hw_check.py` (Ctrl+C to stop).

### Expected results

| Check | Expected |
|---|---|
| I2C scan | `['0x3c']` — empty list = wiring / pin order wrong |
| OLED | Shows `HW CHECK` and live values |
| Buttons, encoder click | Value goes 0 → 1 while pressed |
| Encoder rotation | ENC counts up one way, down the other |
| LEDs | Green blinks; red on while any button pressed |

### Script

```python
# hw_check.py - vaccum-pump breadboard check (Raspberry Pi Pico WH, MicroPython)
from machine import Pin, I2C, ADC
import time

I2C_SDA, I2C_SCL = 4, 5
PIN_ENC_A, PIN_ENC_B, PIN_ENC_SW = 10, 11, 12
PIN_BTN_OK, PIN_BTN_BACK = 13, 14
PIN_LED_RED, PIN_LED_GREEN = 15, 16
PIN_POT_ADC = 27

USE_LEDS = True   # False until the 150 ohm resistors are in place
USE_POT = False   # True to test the 10-turn pot

i2c = I2C(0, sda=Pin(I2C_SDA), scl=Pin(I2C_SCL), freq=400_000)
addrs = i2c.scan()
print("I2C devices:", [hex(a) for a in addrs], "(expect 0x3c)")
oled = None
if addrs:
    import ssd1306
    oled = ssd1306.SSD1306_I2C(128, 64, i2c, addr=addrs[0])
else:
    print("FAIL: no I2C device. Check GND-VDD-SCK-SDA order and 3V3.")

btn_ok = Pin(PIN_BTN_OK, Pin.IN, Pin.PULL_UP)
btn_back = Pin(PIN_BTN_BACK, Pin.IN, Pin.PULL_UP)
enc_a = Pin(PIN_ENC_A, Pin.IN, Pin.PULL_UP)
enc_b = Pin(PIN_ENC_B, Pin.IN, Pin.PULL_UP)
enc_sw = Pin(PIN_ENC_SW, Pin.IN, Pin.PULL_UP)
pot = ADC(PIN_POT_ADC) if USE_POT else None

enc_count = 0
_last_irq = 0

def _enc_irq(_pin):
    global enc_count, _last_irq
    now = time.ticks_us()
    if time.ticks_diff(now, _last_irq) < 1500:
        return
    _last_irq = now
    enc_count += 1 if enc_b.value() else -1

enc_a.irq(trigger=Pin.IRQ_FALLING, handler=_enc_irq)

led_r = Pin(PIN_LED_RED, Pin.OUT, value=0) if USE_LEDS else None
led_g = Pin(PIN_LED_GREEN, Pin.OUT, value=0) if USE_LEDS else None

def pressed(p):
    return p.value() == 0

tick = 0
while True:
    ok, back, sw = pressed(btn_ok), pressed(btn_back), pressed(enc_sw)
    pot_pct = (pot.read_u16() * 100 // 65535) if pot else None
    if USE_LEDS:
        led_g.value(tick % 2)
        led_r.value(1 if (ok or back or sw) else 0)
    line = "OK:{} BK:{} SW:{} ENC:{}".format(int(ok), int(back), int(sw), enc_count)
    if pot_pct is not None:
        line += " POT:{}%".format(pot_pct)
    print(line)
    if oled:
        oled.fill(0)
        oled.text("HW CHECK", 0, 0)
        oled.text("OK:{} BACK:{}".format(int(ok), int(back)), 0, 16)
        oled.text("SW:{} ENC:{}".format(int(sw), enc_count), 0, 28)
        if pot_pct is not None:
            oled.text("POT:{}%".format(pot_pct), 0, 40)
        oled.text("alive" if tick % 2 else "", 0, 54)
        oled.show()
    tick += 1
    time.sleep_ms(250)
```

---

## 10. Firmware plan (draft)

### State machine

```mermaid
stateDiagram-v2
    [*] --> BOOT
    BOOT --> NOT_READY: init HW
    NOT_READY --> READY: OLED ok + settings loaded
    NOT_READY --> ERROR: init failure
    READY --> SETTINGS: encoder turn / click
    SETTINGS --> READY: Back or Confirm
    READY --> VACUUM: Start
    VACUUM --> DONE: timer = 0
    VACUUM --> READY: Back (cancel)
    VACUUM --> ERROR: fault detected
    DONE --> READY: after 3 s or any key
    ERROR --> NOT_READY: Back (acknowledge)
```

| State | Red LED | Green LED | Display | Pumps |
|---|---|---|---|---|
| BOOT / NOT_READY | Solid | Off | "Starting…" / reason | Off |
| READY | Off | Blink 1 Hz | Power %, time, Wi-Fi icon | Off |
| SETTINGS | Off | Blink 1 Hz | Edited field highlighted | Off |
| VACUUM | Off | Solid | **Big MM:SS countdown** + power % | PWM on |
| DONE | Off | Solid 3 s | "DONE" | Off |
| ERROR | Blink 2 Hz | Off | `E0x` + short text | Off |

### Settings (proposed)

| Setting | Range | Step | Default |
|---|---|---|---|
| Power | V_start-based min … 80 % (100 % if bench test approves) | 5 % | 70 % |
| Time | 00:10 … 30:00 | 10 s | 02:00 |
| Pump select | P1 / P2 / Both | — | Both (pending confirmation) |

Settings persisted to flash (`settings.json`). Big timer font via `micropython-font-to-py` (`writer.py`), ~24–32 px digits.

### Error codes (draft)

| Code | Meaning | Phase |
|---|---|---|
| E01 | OLED not found on I2C | 1 |
| E02 | Wi-Fi connection failed (non-blocking warning) | 1 |
| E03 | Server POST failed (non-blocking warning) | 1 |
| E04 | Over-current / stall | 2 (INA219) |
| E05 | Target vacuum not reached in time (leak) | 2 (pressure sensor) |

### Server payload (draft — HTTP POST, JSON)

```json
{
  "device": "vaccum-pump-01",
  "state": "VACUUM",
  "power_pct": 70,
  "time_set_s": 120,
  "time_left_s": 87,
  "pumps": ["P1", "P2"],
  "error": null,
  "ts": "2026-12-13T17:12:00-03:00"
}
```

Sent on every state change and every 5 s while in VACUUM.

---

## 11. Proposed repo layout

```text
vaccum-pump/
├── README.md
├── docs/
│   ├── bom.md
│   ├── bench-test.md
│   ├── wiring.md
│   └── photos/
├── hardware/
│   └── schematic/
└── firmware/
    ├── main.py
    ├── config.py
    ├── lib/            # ssd1306, writer, fonts
    └── tools/
        └── hw_check.py
```

---

## 12. Roadmap

```mermaid
flowchart LR
    P0[Phase 0<br/>Component check<br/>Pump bench test] --> P1[Phase 1<br/>Breadboard: Pico + OLED + UI<br/>+ 1 pump channel]
    P1 --> P2[Phase 2<br/>2 channels on perfboard<br/>Wi-Fi + server POST]
    P2 --> P3[Phase 3<br/>Enclosure integration<br/>pressure / current sensing]
```

| Phase | Deliverable | Status |
|---|---|---|
| 0 | Photos reviewed, BOM, bench-test procedure, `hw_check.py` | 🟡 In progress — bench test pending |
| 1 | Firmware UI + 1 pump channel on breadboard | ⏳ |
| 2 | 2 channels, perfboard, Wi-Fi / server | ⏳ |
| 3 | Case integration, optional sensors | ⏳ |

---

## 13. Open questions

| # | Question | Blocks |
|---|---|---|
| 1 | Bench test results (§8 table) | MOSFET/fuse/charger final sizing, PWM limits |
| 2 | Encoder: buy EC11, or design UI around the 10-turn pot? | UI firmware |
| 3 | Second push button — available? | Breadboard check |
| 4 | Server: own HTTP endpoint, Home Assistant, or MQTT? | Networking firmware |
| 5 | Pumps: independent (P1 / P2 / Both) or always together? | Settings / UI |

---

## 14. Safety notes

- Never wire mains (110/220 V) inside the printed case — use the closed external charger.
- Do not recharge or puncture the old IMR 14500 cell; recycle it at a battery collection point.
- Always use LED series resistors; Pico GPIO max 12 mA per pin.
- Keep stall tests ≤ 2 s to avoid burning the motor brushes.
- Encoder, OLED and pot on **3V3** only — Pico GPIO is not 5 V tolerant.